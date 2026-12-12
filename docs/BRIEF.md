# Quorum in Brief

*Project write-up, 2026-12-11 (written 2026-12-12 by a scheduled run). Build Log #21. A sample build on synthetic data, not a client engagement. Every claim cites the file, decision (D-) or pull request it rests on; anything this run could not check says "not verified".*

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | The PRD's four roles in a synthetic 120-unit condominium association, "Larkspur Commons": a board secretary who runs the meeting and needs quorum and the deciding clause, an owner who voted no and wants proof it counted, a treasurer who posts dues and assessments to the cent, and a manager who runs violations (`prd-quorum.md`, Personas; D-1). Nobody real uses it; there are no users or customers. |
| **What was decided** | Every ballot gets exactly one code from a closed set of 15 reject codes, in a stated order (D-11). Proxies never chain (D-14). An owner's own vote overrides a proxy already counted for the unit (D-26). Thresholds and quorum rules are data, and the eval prints every outcome under all six bases and both modes (D-15, D-16). A tie is never broken by the machine (D-17). Receipts are hashes in a Merkle root that anyone can recompute (D-2, D-18). At close, the database stops the application from reading who cast which ballot (D-20, D-38). An association with voting history is archived, never deleted (D-43). Nothing is sent (D-44). |
| **What was left out** | Coercion resistance and receipt-freeness: a voter who shows the receipt and nonce proves how they voted (D-2). Also left out: real bylaws (O-9), certified election compliance, cumulative voting (O-4), write-ins, nominations, proxy caps (O-2), a delinquency grace period (O-3), runoffs after a tie (O-5; the board runs one by hand), payment collection and liens, and sending any notice. See `docs/CLOSEOUT.md`, "What it does not do". |
| **The complete journey** | The board imports the roster (write-once) and creates a meeting from its rules JSON. It imports proxies and sees each one's code at intake, plus the delinquent list as of the record date. Ballots arrive two ways: the desk enters a paper ballot, and a homeowner linked by invite casts their own and gets a receipt and nonce. A second ballot for the same unit is received, rejected as `DUPLICATE_UNIT` and given its own receipt. The board closes and seals the meeting. The results page shows every contest under every rule, the recount check and the downloadable `published.csv`, and the homeowner checks their receipt against the root. Dues, a violation with its fine, and the archive rule finish the walk (`docs/DEMO.md`, Acts 2 and 3). |
| **Why someone comes back in week three** | Not designed for, not verified. The repo records no return-visit hook and no usage data, and nothing is deployed (`docs/CLOSEOUT.md`, cost review). In the product's own model, an association comes back for the monthly dues run, the next step in a violation (hearing, then fine or dismissal) and the next meeting (D-47, D-22). None of that has been observed with real people. |
| **Design** | Minute-book paper, warm ink and one oxblood accent, with system font stacks only (no web font, icon font or image), all in one stylesheet over semantic HTML (`docs/DESIGN_BRIEF.md`, D-56; `docs/DESIGN_SYSTEM.md`, D-57). An outcome is a word first, then a glyph, then a colour. A tie gets its own amber family, because the machine stopped on purpose. The receipt limit is the most visible text on the page. axe reported 0 violations on 20 page states in light and dark (`NEXT.md`, follow-up gate). |

## What it is

Quorum is HOA and co-op governance for an invented 120-unit condominium. It covers elections with ballots, quorum, votes weighted by unit share, proxies, resolution thresholds, a secret ballot with a tally anyone can recount, a small dues ledger and a violation workflow. Every owner, unit, share, proxy, ballot and ledger entry is generated from a seed (`tools/build_fixtures.py --seed 20261025`, D-1). It is a learning project. Its lesson is the pure tally engine (`src/tally/`) and the sealed-link schema around it (`prd-quorum.md`, Positioning note).

**The receipt limit, as every screen states it:** a receipt **proves inclusion; it does not hide how you voted from anyone you show it to** (README; D-2). The scheme gives individual verifiability and tally verifiability. It is not coercion-resistant or receipt-free, and nothing here is a certified election system. The rules vocabulary is a design, not legal advice. No real association's declaration, bylaws or state statute is modeled.

## The problem it models

From the PRD: an annual meeting run by volunteers with a sign-in sheet, a stack of proxy forms and an ownership spreadsheet, counted once in a room, so the losing side has to take the result on faith. Real disputes turn on the questions the spreadsheet gets wrong. Does a proxy count when the owner also showed up? Could a delinquent unit vote? Does 43 to 34 "pass" when the bylaws count all 120 units? Is an abstention a no? What happens when two candidates tie? (`prd-quorum.md`, Problem Statement)

## What was built

| Phase | What | Where it is proven |
|---|---|---|
| 1 | The pure tally engine: 15 reject codes in order, quorum in both modes plus direct-only, six resolution bases, plurality with ties left open, receipts, the Merkle root and commitments | `tally:eval` 113 received / 87 counted / 26 rejected, 0 differences against the Python reference; 20 shuffles give one commitment (`docs/EVAL.md`) |
| 2 | Tables, append-only triggers, a cast path through one database function, and close-and-seal, which revokes the application's read on the voter link | `tally:eval:db`: the same 113 ballots through the tables, 0 differences; the published export is byte-equal; tamper tests are asserted on their SQL error codes (`docs/EVAL.md`, Phase 2) |
| 3 | Screens (meetings, vote, desk, results, roster, ledger, violations, archive), the dues ledger with a visible ROUNDING line, the violation state machine, notices queued and never sent | 458 vitest tests; 15/15 e2e; axe 0 violations (`docs/EVAL.md`, Phase 3) |
| Follow-ups (PR #2) | The desk page is not-found for non-board members (D-62), proxy revocation (D-63), special-assessment posting (D-64) | CI green on ac7cf36: vitest 608 passed / 27 skipped, Playwright 19 passed (`NEXT.md`, 2026-11-16) |
| Upkeep | saas-foundation merged forward from v1.3.0 to v1.7.0 | PRs #3–#10; `FOUNDATION_VERSION` |

**What the numbers mean.** Every "0 differences" above is agreement between the TypeScript engine and a Python reference written by the same author, on 113 synthetic ballots with 26 injected rejects and 16 named traps (D-24). It shows the code does what the spec says. It does not show that the spec matches any real association's bylaws, and it says nothing about coercion or vote-buying.

## The decisions that shaped it

- **Weighted and one-unit-one-vote elect different boards, and the eval prints both.** On the fixture, the weighted board election (E1) elects C-02, C-04 and C-05; by units it would elect C-01, C-02 and C-04 (`docs/EVAL.md`).
- **The same vote passes under some rules and fails under others.** R3 is 40 yes to 39 no. It fails under its own basis, a majority of all units (40 × 2 ≤ 120), and the eval shows it passing under two other bases (`docs/EVAL.md`; D-16).
- **Quorum is met only through proxies:** 87 of 120 units with proxies, 51 of 120 direct only. The report always shows both (D-15).
- **A tie stays open.** E2 ends `TIE_UNRESOLVED C-13, C-14`, and `tally:lint` refuses any sort in `seats.ts` (D-17, D-30).
- **The owner's own vote beats a proxy** (D-26, an owner reversal of the original first-cast-wins default, O-1). On the tables, that is an appended status event, never an UPDATE (D-31).
- **The published list carries each ballot's share** so the weighted totals can be recounted from it alone (D-37). The cost: a rare share value partially identifies a unit (151 bps is one of 4 penthouses). That is stated, not solved.
- **A hand derivation was wrong.** The Phase 3 draft said a $35,001 budget leaves a 1-cent rounding line; it is 76 cents (D-47).

## Status

- **Not deployed.** The cost review on 2026-10-27 found no Vercel project, no Neon database, no LLM calls and no storage ($0 by absence; `docs/CLOSEOUT.md`). `vercel.json` carries an inert cron. Whether any deployment was created after 2026-10-27 is **not verified** (no Vercel access from a scheduled run).
- **Code:** all 11 PRs are merged; `main` is `ed0aff3` (PR #11, 2026-12-08), and CI on it succeeded (run 48149151996). Foundation is at v1.7.0 (PR #10).
- **Earlier write-ups:** an exec brief also titled *Quorum in Brief* (a Claude artifact linked in `docs/CLOSEOUT.md` and `NEXT.md`, last noted as v5 on 2026-10-27) and two LinkedIn drafts, Ledger #129 and #130. This run could not open either, so overlap with this file, and whether the posts went out, are **not verified**.

## What is next (from the repo, not new proposals)

- `docs/CLOSEOUT.md` § By hand: push the `v1.3.0` tag so the tag shim in `ci.yml` can go; delete the `ci-proof-1-14` branch; add the quorum row to saas-foundation `CLONES.md`; take the upstream `requireOrg` 500-not-403 fix to saas-foundation. This run did not check which of these are done; **not verified**.
- Open defaults still in force: O-2 to O-9 (`docs/decisions.md`, "Open").
- If a database beyond the laptop is ever created: `npm run db:roles` and the `quorum_web` login (D-42, `docs/deploy-roles.md`).

Technical detail: `docs/WRITEUP.md`. Demo script: `docs/DEMO.md`.
