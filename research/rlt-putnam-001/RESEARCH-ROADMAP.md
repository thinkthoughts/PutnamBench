# Research roadmap

This is a planning document. Each stage needs its own explicit approval from Dan Hawkley, and approval of one stage leaves the next one unauthorized.

## Proposed order

| Step | Stage | Priority | Why here | Prerequisites |
| --- | --- | --- | --- | --- |
| 0 | Maintainer consultation | P1 | Settles what may be read, reviewed and published | Dan's approval to send `OUTREACH-DRAFT.md` |
| 1 | 001A Inventory | P1 | Later stages need stable identifiers. Uses text analysis, with no builds | Approval; ideally step 0 sent |
| 2 | 001E Synthetic controls | P1 | Detection must be shown on known faults first | Approval; toolchain versions registered |
| 3 | 001C Trust boundaries | P1 | Runs on the 001E fixtures | 001E sealed; TB-03 and TB-04 resolved |
| 4 | 001D Checker feasibility | P2 | Depends on observed native signals and available storage | 001C accepted; resource budget approved |
| 5 | 001B Correspondence | P2 | Highest contamination exposure and the most human review | 001A and 001E accepted; maintainers' answer on file |

001E precedes 001C because 001C consumes its fixtures. 001B comes last because its review notes carry the greatest risk of becoming hints.

## Gates

Every stage passes through the same gates:

1. **Registration:** criteria, controls and expected outcomes sealed.
2. **Authorization:** explicit approval from Dan Hawkley.
3. **Developer verification:** results recorded, including `FAIL` and `BLOCKED`.
4. **Independent VPS acceptance:** a clean run by a separate operator or session.
5. **Decision:** accept with stated scope, amend, or stop.

## Items currently BLOCKED

| Item | Waiting for |
| --- | --- |
| Equivalence proofs, refutations or counterexamples involving benchmark statements | Maintainer consultation and explicit RLT authorization |
| Publishing semantic review notes on benchmark statements | Maintainer consultation and explicit RLT authorization |
| Publishing exports or compiled artifacts of benchmark statements | Maintainer consultation and explicit RLT authorization |
| Isabelle execution | A registered Isabelle version (TB-03) |
| Coq execution | A registered, resolved package set (TB-04) |
| Nanoda, OxiLean and RLT-RV at Lean 4.37.1 | Compatibility shown on synthetic fixtures (TB-01, TB-02) |

## Questions for the maintainers

1. The Phase 0 inventory on this public branch lists identifiers, coverage and naming anomalies. Are you comfortable with that, and may a fuller 001A inventory be public?
2. How should suspected statement defects be reported, so that a report does not itself become a hint?
3. May human reviewers record notes comparing statements across languages? If so, should the notes stay private?
4. Is it acceptable for AI tools to read statements while preparing an inventory or comparison?
5. Do equivalence proofs between two formalizations of one problem fall under your request about proofs?
6. Which Isabelle version, and which Coq package versions, do you treat as the reference?
7. Are the differences in answer handling between Coq and the other languages intended?
8. Is related statement-review work already under way that RLT should avoid duplicating?

## Upstream movement

The benchmark changes often: three merges landed on the day of this registration. Results stay tied to their pin. A later upstream correction is recorded beside the earlier result, which stays as it was. Moving the pin requires an amendment.

## Recommended next decision

Decide on the outreach first, then consider authorizing 001A alone. 001A is the smallest useful step: it uses no theorem prover and tests the Phase 0 counts independently.
