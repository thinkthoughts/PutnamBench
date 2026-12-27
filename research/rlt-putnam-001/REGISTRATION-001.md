# RLT-PUTNAM-001 · Registration 001 (Phase 0)

**Independent Cross-System Verification and Statement Integrity of PutnamBench**

| Field | Value |
| --- | --- |
| Research ID | `RLT-PUTNAM-001` |
| Phase | 0: registration only |
| Date | 2026-12-27 |
| Proposed priority | P1 (proposal; the RLT Priority Register is unchanged) |
| Approver | Dan Hawkley |
| Prepared by | Claude (Anthropic), under Dan Hawkley's direction |
| Branch | `rlt-putnam-001a` of `thinkthoughts/PutnamBench` |
| Upstream pin | `trishullab/PutnamBench` `main` at `d409f06a0cac987f60c4b03e7aa86a6729a54ac3` |
| Fork pin | `thinkthoughts/PutnamBench` `main` at `d409f06a0cac987f60c4b03e7aa86a6729a54ac3` |
| Authorization | Stages 001A to 001E are all **UNAUTHORIZED**; every stage result is `NOT_RUN` |

## 1. Research question

PutnamBench states competition problems in Lean 4, Isabelle and Coq. This programme asks how four things can be kept distinct across those systems:

1. **The original mathematical statement**, as published in natural language.
2. **Its written formal representation**, the source text in one formal system.
3. **A formally established relationship or proof**, accepted by a named checker under named axioms.
4. **The physical record of verification**: exact inputs, tool identities, logs and digests from a run that took place.

Evidence for one of these is recorded as evidence for that one alone. Two consequences are used throughout:

- A successful build shows that source text elaborates. It leaves open whether statements are correct, whether they agree across languages, and whether anything has been independently verified.
- A shared problem identifier shows an intended correspondence. Mathematical equivalence needs its own evidence.

## 2. Relation to existing RLT research

| Programme | What it contributes | What RLT-PUTNAM-001 adds |
| --- | --- | --- |
| RLT-RV | Reconciliation of claims with verification evidence | A three-system corpus in which the claims are statements, mostly without proofs |
| EquaCert | Cross-kernel checking of one mathematical development | Breadth: correspondence questions over many separately written statements |
| Refuto | Search for misformalized Lean statements | Cross-language comparison; Refuto's defect search is reused by reference and is outside this scope |
| OxiLean, Nanoda | Alternative checkers for Lean declarations | A feasibility question about coverage; engine development stays in those programmes |

## 3. Binding constraints

`CONTAMINATION-POLICY.md` is part of this registration and binds every stage. In short: benchmark problems stay unsolved, benchmark statements stay unmodified, and executable controls use only independently constructed synthetic fixtures. An activity with a material contamination risk is `BLOCKED` until the maintainers have been consulted **and** RLT has explicitly authorized it.

## 4. Registered stages

| Stage | Title | Proposed priority | Result | Authorization |
| --- | --- | --- | --- | --- |
| 001A | Inventory and reproducibility | P1 | `NOT_RUN` | UNAUTHORIZED |
| 001B | Cross-system statement correspondence | P2 | `NOT_RUN` | UNAUTHORIZED |
| 001C | Verification trust boundaries | P1 | `NOT_RUN` | UNAUTHORIZED |
| 001D | Independent verification feasibility | P2 | `NOT_RUN` | UNAUTHORIZED |
| 001E | Synthetic adversarial controls | P1 | `NOT_RUN` | UNAUTHORIZED |

`PROPOSED-ACCEPTANCE-MATRIX.md` defines the question, scope, inputs, pins, criteria, controls, evidence, limits and stop conditions for each stage. `RESEARCH-ROADMAP.md` gives the proposed order.

## 5. Result vocabulary

| Result | Meaning |
| --- | --- |
| `PASS` | The registered criterion was met, with the registered evidence. |
| `FAIL` | The registered criterion was evaluated and was not met. |
| `BLOCKED` | Evaluation cannot proceed; the missing prerequisite, capability or decision is named. |
| `NOT_RUN` | Evaluation has not been attempted. |

A result applies to one criterion at one pin. `BLOCKED` and `NOT_RUN` are reported beside every `PASS` count. Developer verification and independent VPS acceptance are recorded as separate results, and a developer `PASS` is never promoted to an acceptance `PASS`.

## 6. What Phase 0 did

- Read the repository at the pin, including its Git history and commit messages.
- Counted files, identifiers, placeholders and metadata with text tools (`UPSTREAM-INVENTORY.md`).
- Read public documentation on external checkers (`TRUST-BOUNDARY.md`).
- Wrote the files in this directory.

## 7. Registration integrity declarations

| Check | Status at registration |
| --- | --- |
| Upstream benchmark files unmodified | Confirmed: the diff against the pin adds files under `research/rlt-putnam-001/` only |
| Benchmark proofs, sketches, hints or answers generated | None |
| Benchmark builds or evaluations executed | None; Lean, Lake, Isabelle and Coq were never invoked |
| Automated provers applied to benchmark problems | None |
| Experimental stages authorized | None |
| Upstream issues, pull requests or messages | None; `OUTREACH-DRAFT.md` is unsent |

**CI note.** `.github/workflows/lean.yml` runs a full Lean build on every push to any branch. Registration commits carry `[skip ci]` so that pushing them starts no benchmark build on the fork.

## 8. Amendments

This registration is changed only by a numbered amendment with its own manifest. Earlier versions stay in Git history. Moving the upstream pin is an amendment.
