# Proposed authorization record · RLT-PUTNAM-001A

**Status: PROPOSED. UNAUTHORIZED. Result: `NOT_RUN`.**

This record takes effect only when Dan Hawkley completes section 8 or gives equivalent written approval that names this file's SHA-256.

## 1. What would be authorized

A reproducible, text-only inventory of PutnamBench at `d409f06a0cac987f60c4b03e7aa86a6729a54ac3`, following the 001A section of `PROPOSED-ACCEPTANCE-MATRIX.md` (criteria A1 to A7).

| Work item | Content |
| --- | --- |
| W1 | Seal the enumerator specification, output schema and synthetic control tree |
| W2 | Write enumerator 1, and run it on the synthetic controls |
| W3 | A separate session writes enumerator 2 from the specification alone |
| W4 | Run both on the pinned checkout and compare the outputs |
| W5 | Reconcile with the upstream-reported counts and the Phase 0 observations |
| W6 | Seal the developer result and prepare the VPS acceptance package |

W3's author works without access to enumerator 1, its output, or `UPSTREAM-INVENTORY.md`.

## 2. What stays outside

- Running Lean, Lake, Isabelle, Coq or any prover.
- Judging whether a statement is correct, faithful or equivalent to another.
- Editing, normalizing or republishing benchmark files.
- Contacting upstream.
- Stages 001E, 001C, 001D and 001B, and the VPS acceptance run, which needs its own go-ahead.

## 3. Preconditions

| ID | Precondition | State on 2026-12-27 |
| --- | --- | --- |
| P1 | Written authorization from Dan Hawkley | Open |
| P2 | Outreach sent by Dan, or his written decision to proceed first | Open |
| P3 | Overlap review complete for the five listed issues, or waived in writing | Open (`NOT_RUN`) |
| P4 | Private storage chosen for 001A outputs | Open |
| P5 | Pin confirmed, or moved by amendment | Pin matched upstream `main` when this record was written |
| P6 | Python version registered; standard library only | Open |

## 4. Contamination controls

- Scripts read the files, and people and AI sessions see only names, counts, categories and digests.
- Redaction is tested on synthetic answer strings before any benchmark file is read.
- An output check rejects any record containing statement or answer text.
- Outputs stay private while Addendum 001 decision D-06 is in force.
- Commits to the fork carry `[skip ci]`, because upstream's workflow builds Lean on every push.

If the maintainers ask for a limit on AI or automated reading of statements, the stage becomes `BLOCKED`.

## 5. Expected outcomes

These predictions are registered before execution:

- File counts of 684 Lean, 640 Isabelle and 412 Coq.
- 685 informal entries with unique names.
- Agreement with the remaining Phase 0 counts. A disagreement is reported, and the Phase 0 text stays as sealed.

Matching a prediction supports the inventory only. It establishes nothing about mathematical correctness.

## 6. Result rules

| Result | Condition |
| --- | --- |
| `PASS` | A1 to A7 are met, every negative control behaves as registered, and both enumerators agree or every difference is explained |
| `FAIL` | Any criterion is evaluated and unmet |
| `BLOCKED` | A precondition or capability is missing |
| `NOT_RUN` | Not attempted |

A developer `PASS` leaves independent VPS acceptance as `NOT_RUN`.

## 7. Stop conditions

Stop and report if answer or statement text reaches an output; the pin changes; an upstream file is modified; a build becomes necessary; the enumerators disagree without explanation; or the maintainers ask for a pause. Otherwise stop after W6.

## 8. Authorization (to be completed by Dan Hawkley)

| Field | Entry |
| --- | --- |
| Decision (authorize, amend or decline) | |
| SHA-256 of this file | |
| P2: outreach sent, or proceed first | |
| P3: overlap review complete, or waived | |
| P4: private storage location | |
| Additional limits | |
| Name and date | |
