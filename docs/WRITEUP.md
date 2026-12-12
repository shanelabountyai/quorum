# Quorum: technical write-up

*Written 2026-12-12 by a scheduled run, for `main` at `ed0aff3`. Build Log #21. Synthetic data only (D-1). Every number below is agreement between a TypeScript implementation and a Python reference written by the same author, on fixtures that author generated: 113 ballots, 26 injected rejects, 16 named traps (D-24). None of it says the spec matches any real association's bylaws. The receipt scheme gives individual and tally verifiability and is **not coercion-resistant or receipt-free**: a voter who shows the receipt and nonce proves how they voted (D-2). Nothing here is a certified election system.*

## 1. Shape of the system

| Layer | Where | Rule |
|---|---|---|
| Tally engine | `src/tally/` (17 files; `seats.ts`, `canonical.ts`, `tally.ts` among them) | pure: no database, clock, randomness, network, `process.env`, float or `new Date`; no sort in `seats.ts`; `tally:lint` greps for all of it (D-7, D-30; `docs/EVAL.md`) |
| Write layer | `src/meetings/` (`db`, `cast`, `close`, `published`, `eligibility`, `revoke`, `clock`, …) | every call runs as the `quorum_app` role via `SET LOCAL ROLE` (D-33); the one module that turns an instant into the meeting axis is `clock.ts` (D-51) |
| Ledger, violations, notices | `src/ledger/`, `src/violations/`, `src/notices/` | integer cents with money ported from Gavel (LoanBook lineage); the state machine as data; outbox only (D-21, D-22, D-44) |
| Schema | `prisma/schema/quorum.prisma`, hand-written SQL migrations | calendar strings with CHECKs; append-only triggers; `SECURITY DEFINER` cast and close functions; the seal trigger (D-19, D-20, D-33) |
| Screens | `src/app/o/[org]/…` | every page guarded, every action an `orgAction` the INV-01..04/22 harness attacks (README) |
| Oracle | `tools/tallylib.py`, `reference_tally.py`, `build_fixtures.py`, `golden_answers.py`, `verify_fixtures.py` | test oracles, stdlib only; product code never reads `answer_key_ballots.csv` or `expected_*.csv` |

Stack: a clone of saas-foundation (cloned at v1.3.0, merged forward to v1.7.0 through PRs #3–#10), Next.js 16, Prisma 7, PostgreSQL 17, vitest and Playwright on port 6200 (D-4, D-54). Kept from the foundation: orgs, roles, invites, audit and the outbox. Billing was removed (D-27); share links are left unwired (D-5). `quorum_app` is `BYPASSRLS`, so the foundation's forced RLS behaves as it did in v1.5.0, while the runtime login `quorum_web` stays `NOBYPASSRLS` (D-61, D-42).

## 2. The hard problems and how they were solved

### 2.1 One code per ballot, in a stated order

Every ballot gets `COUNTED` or exactly one of 15 reject codes. The precedence runs unit, then window, then proxy checks P-1..P-8, then owner of record, then delinquency, then duplicate or superseded (D-11). Selection-level codes void one contest on one ballot, never the whole ballot (D-12). A rejected ballot still gets a receipt and is still a leaf in the Merkle root, with its code published. On the fixture: 113 received, 87 counted, 26 rejected across 15 codes (`docs/EVAL.md`).

### 2.2 Order independence

The engine evaluates a set in `(cast_at, ballot_id)` order whatever order it arrives in (D-7). Proof: 20 seeded shuffles give the same 113 labels, receipt set, totals, root and meeting commitment (D-29, `tests/tally/shuffle.test.ts`). The live cast path labels one ballot at a time, so it agrees with the engine only if arrival order is that order. The cast path therefore refuses a ballot from the past (`CAST_OUT_OF_ORDER`, D-36). This was found when a file-order replay mislabelled one ballot (`docs/EVAL.md`, Phase 2).

### 2.3 The owner overrides the proxy, without an UPDATE

An owner's own direct cast supersedes a proxy ballot already counted for the unit (D-26, rule E-9). `Ballot` has no status column. A ballot's label lives only in append-only `BallotStatusEvent` rows: seq 1 at cast, then seq 2 `PROXY_SUPERSEDED_BY_OWNER` when the owner votes (D-31). The fixture replay writes 114 status events for 113 ballots: the 113 labels at cast plus the one relabel (`docs/EVAL.md`).

### 2.4 Rules as integer inequalities, and ties left open

Quorum is computed both on units and on shares, plus direct-only, every run (D-15). The six resolution bases are each one integer inequality: majorities are strict and two-thirds is `>=` (D-16). Shares are basis points that must sum to exactly 10000 as of the record date, or the engine refuses with `RULES_INVALID` (D-9). Elections are plurality top-N. The seat boundary is found by counting, never by sorting, and a boundary tie is `TIE_UNRESOLVED` with the tied ids listed (D-17, D-30). A planted `Math.random()` plus an id sort in `seats.ts` fails `tally:lint` with three named lines (`docs/EVAL.md`).

### 2.5 Receipts, Merkle root, commitments

A receipt is `SHA-256(ballot_id | nonce | canonical choices)`. Leaves are sorted and the odd node is carried up. Each contest commitment binds the root and that contest's canonical totals (D-2, D-18). Canonical JSON was written fresh, not ported: the reuse scan found that the donor's `JSON.stringify` would have disagreed with Python's `ensure_ascii` on non-ASCII (D-55). Public ballot ids are random, so arrival order cannot be recovered from them (D-40). The first id guard exhausted its own id space in its own test and was replaced with a per-unit guard (`NEXT.md`, third session).

### 2.6 A recount from the public list alone

Since D-37, the published list carries each ballot's `bps_as_of`. `tally:recount` therefore recomputes the root, the totals in both modes, every result and every commitment from `published_ballots.csv` plus `meeting.json`: 45 values match, 0 differ, and 1 is not recomputable (the direct/proxy split, since no proxy flag is published). In the demo, flipping one YES to NO in the file makes the recount exit 1 and name R1 (`docs/EVAL.md`; `docs/DEMO.md` step 4). The cost is that a rare share value partially identifies a unit. That is stated, not solved.

### 2.7 The sealed voter link

`BallotSecret` is the only join from a ballot to its unit and caster. It is written by `quorum_cast_ballot` (`SECURITY DEFINER`, the only function that may write a ballot), and at close a trigger revokes `SELECT` on it from `quorum_app` (D-20, D-33). The REVOKE is table-wide, not per meeting, and the owner kept that (D-38). After close, a read as the app role fails with SQLSTATE `42501`, and the recount runs from `Ballot` rows alone (`docs/EVAL.md`, Phase 2). The stated limit: the seal hides the link from the application, not from whoever holds the owner role or the logs. A deployment whose runtime connection is a superuser proves nothing, which is why the runtime login is the separate `quorum_web` role (D-33, D-42).

### 2.8 Money and the association's books

Monthly dues per unit are `floor(budget × bps / 10000)` in bigint cents, and the remainder posts as a visible `ROUNDING` line, so the month sums to the budget exactly (D-21, D-47). A budget of $35,001.00 gives 3,500,024 cents charged plus a 76-cent ROUNDING line. The Phase 3 draft had said 1 cent (`docs/EVAL.md`, Phase 3). The violation state machine is data: 6 legal edges, with illegal pairs refused as `TRANSITION_INVALID`, and a fine posts to the ledger in the same transaction (D-22, D-48). A special assessment must be declared before the meeting's first ballot, so owners vote on the amount that gets billed (D-64, D-65).

### 2.9 Nothing leaves, nothing is deleted

Notices are queued to the outbox and never drained; re-adding the drain would be a decision, not a fix (D-44). An org with append-only history is archived through `OrgArchive`, and both `beforeOrgDelete` and a trigger refuse deletion (D-43).

## 3. Testing and gates

| Gate | Result | Source |
|---|---|---|
| `tally:eval` | 113 / 87 / 26; 0 differences across `expected_ballots.csv` (113 rows), `expected_totals.csv` (42), `expected_results.csv` (7), `expected_quorum.csv` (13) | `docs/EVAL.md` |
| Golden cases | GT-01..GT-21, GQ-01..GQ-12 pass in TypeScript; results identical under `TZ=America/Chicago` and `TZ=UTC` | `docs/EVAL.md` |
| Shuffle | 20 orders, one root and one meeting commitment | `docs/EVAL.md`, D-29 |
| From the database | `tally:eval:db` 0 differences; published export byte-equal; tamper tests on SQLSTATE (`42501`, `P0001`) | `docs/EVAL.md`, Phase 2 |
| The gate goes red on purpose | one edited total on the throwaway branch `ci-proof-1-14` turns CI red on `tally:eval` (run 40261860620) | `NEXT.md`, CI runs |
| Schema | `prisma migrate diff --exit-code` in CI: the hand-written migrations equal the schema | `NEXT.md`; `.github/workflows/ci.yml` |
| Suite size | 380 tests (Phase 2) → 458 (Phase 3) → 488 (follow-ups, local) → 608 passed / 27 skipped in CI on ac7cf36 | `docs/EVAL.md`; `NEXT.md` |
| Browser | 19 Playwright tests passed in CI on ac7cf36; axe 0 violations in light and dark | `NEXT.md` (2026-11-16) |
| CI on `main` | `ed0aff3`: success, 2026-12-08 (run 48149151996) | GitHub Actions |

CI runs the whole job, and the Postgres service, under `TZ=America/Chicago`, so a `Date` on the meeting axis would go red (D-8; `ci.yml`). It skips docs-only pushes (`paths-ignore: docs/**, **.md`). A second job, `modules-removed`, proves the tree builds without billing.

## 4. What broke, and what it taught

- **Hand derivations were wrong.** GT-14 expected `OVERVOTE` for exactly `seats` selections and was corrected before freeze (Review log). The Phase 3 draft's 1-cent rounding was really 76 cents (D-47). No expected value was edited to pass a test (D-25).
- **A malformed `cast_at` was silently `EARLY`.** The engine now raises `INPUT_INVALID`, and the database enforces the format (Review log).
- **Prisma 7 dropped a flag.** `--shadow-database-url` turned `migrate diff` red twice (runs 40320715574, 40321120165) and was replaced by a `SHADOW_DATABASE_URL` env read in `prisma.config.ts` (`NEXT.md`).
- **The template's own e2e expected the template's home page** and went red when the clone replaced it (run 40353005303; fixed in 35d3ab9).
- **The demo walk found three things the tests did not** (`docs/DEMO.md`): a member on an owner-only page gets HTTP 500, not 403 (the template's `requireOrg` throws; the fix belongs upstream); the violation form needs a reload between steps; npm 11 skips `postinstall`.
- **Renumbering.** Follow-up decisions written on a branch collided with `main`'s and were renumbered D-56..D-59 → D-62..D-65 in the merge. Older commit messages keep the old numbers (D-66).

## 5. Limits and not verified

- **Agreement, not correctness** (D-24): the same author wrote the spec, the fixtures and the code.
- **Not coercion-resistant, not receipt-free** (D-2). The seal does not hide the link from the database owner (D-39, D-42). The share on the published list partially identifies rare units (D-37).
- **Not generated by the fixtures:** write-ins, cumulative voting, proxies with instructions, a combined ballot for an owner of two units, malformed JSON ballots, time-zone boundaries, a meeting that fails quorum, a resolution tie (GT-10 only), real bylaws (`docs/EVAL.md`, "Not generated").
- **The live demo meeting has 3 ballots**, so its quorum fails; the 113-ballot story is the terminal act (`docs/DEMO.md`).
- **Not verified in this run:** whether any deployment exists after the 2026-10-27 cost review; whether the `CLOSEOUT.md` "By hand" items (the `v1.3.0` tag, the `ci-proof-1-14` branch, the `CLONES.md` row, the upstream 500 fix) are done; the content of the exec brief artifact; whether LinkedIn #129 and #130 were posted. Tests were not re-run here: the change is docs-only, and CI skips docs-only pushes.

## 6. Sources

`CLAUDE.md` · `README.md` · `NEXT.md` · `prd-quorum.md` · `docs/decisions.md` (D-1..D-66, O-2..O-11, Review log) · `docs/EVAL.md` · `docs/DEMO.md` · `docs/CLOSEOUT.md` · `docs/DESIGN_BRIEF.md` · `docs/DESIGN_SYSTEM.md` · `docs/deploy-roles.md` · `.github/workflows/ci.yml` · `vercel.json` · `FOUNDATION_VERSION` · PRs #1–#11.
