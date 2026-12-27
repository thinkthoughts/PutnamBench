# Proposed acceptance matrix

**Status of everything below: proposed, UNAUTHORIZED, `NOT_RUN`.** Results use `PASS`, `FAIL`, `BLOCKED` and `NOT_RUN` as defined in `REGISTRATION-001.md`.

## Rules common to all stages

- **Pin.** Upstream `d409f06a0cac987f60c4b03e7aa86a6729a54ac3`, unless amended.
- **Order.** Criteria, controls and expected outcomes are sealed in a manifest before execution.
- **Two lanes.** The developer result and the independent VPS acceptance are separate records. Acceptance uses a clean checkout, a different operator or session, and the sealed inputs.
- **Evidence.** Each result keeps its command, exit status, full log, tool version and digest, input digests, and start and end time.
- **Exit status.** An exit status alone never establishes `PASS`; the registered output is checked too.
- **Thresholds.** Counts used as criteria come from the sealed inputs. Time, memory and disk budgets are measured on synthetic fixtures and then registered.
- **Reporting.** `BLOCKED` and `NOT_RUN` appear beside every `PASS` total.
- **Common stop conditions.** Stop on any breach of `CONTAMINATION-POLICY.md`, a changed pin, a modified upstream file, a manifest mismatch, or work that would exceed the approved scope.

---

## RLT-PUTNAM-001A · Inventory and reproducibility

| Field | Proposal |
| --- | --- |
| Research question | Can every benchmark artifact be enumerated reproducibly, and do the results reconcile with the upstream-reported counts? |
| Scope | File and declared identifiers, years, language coverage, placeholders, answer slots, metadata, dependency pins, CI |
| Exclusions | Builds, elaboration, judgments about statement content, corrections |
| Required inputs | Pinned checkout; `UPSTREAM-INVENTORY.md` as the prediction to test |
| Pinned dependencies | Python version and standard library only, or versions registered before the run |
| Independence limits | Text analysis approximates each language's parser. A second enumerator should be written separately from the first |
| Reproducibility | Two runs from clean checkouts give byte-identical output; one is on the VPS |

**Acceptance criteria**

| ID | Criterion |
| --- | --- |
| A1 | Every tracked file under the language directories is classified exactly once, with an explicit "unclassified" class |
| A2 | File counts per language are compared with 684, 640 and 412, and every difference is explained |
| A3 | File name, declared theorem name and answer name are recorded separately; every mismatch is listed |
| A4 | Each coverage gap is classed as missing translation, duplicate identifier, alternative formulation, intentional task variant, or undetermined |
| A5 | Answer-inlined variants are recorded as task variants, separate from statements |
| A6 | Dependency pins are listed per language, with each unpinned dependency named |
| A7 | Output contains no statement text or answer text |

**Negative controls** (synthetic directory tree): a missing file; a duplicated declared name; a file whose declared name differs from its own; a placeholder word inside a comment; a nested comment; an unexpected session letter; an answer string that the redaction must remove.

**Evidence:** machine-readable inventory, reconciliation table, control results, manifest.

**Stop conditions:** answer text reaches an output; the two enumerators disagree without explanation; a build becomes necessary.

---

## RLT-PUTNAM-001B · Cross-system statement correspondence

| Field | Proposal |
| --- | --- |
| Research question | How can corresponding statements in Lean, Isabelle and Coq be compared so that the strength of each correspondence claim is explicit? |
| Scope | A method, a review form and a calibration on synthetic triples; then a sample of benchmark identifiers if separately authorized |
| Exclusions | Formal equivalence proofs, refutations or counterexamples on benchmark statements; edits; public defect lists |
| Required inputs | Accepted 001A inventory; accepted 001E fixtures; the maintainers' answer on review notes |
| Pinned dependencies | Library documentation at the pinned Mathlib revision, and at registered Isabelle and Coq versions |
| Independence limits | Reviewers share training and sources. AI review is recorded as AI review and never counts as a human reader |
| Reproducibility | A second reviewer completes the same form without seeing the first; disagreements are kept |

**Three levels, recorded separately**

| Level | Claim | Evidence |
| --- | --- | --- |
| S1 Syntactic correspondence | Identifiers and visible structure match | Tool output |
| S2 Human-reviewed semantic correspondence | A named reader judges that the statements say the same thing | Completed form and reasons |
| S3 Formally established equivalence | A checker accepted a stated equivalence between registered encodings | Proof and assumption report. **Synthetic fixtures only; `BLOCKED` for benchmark statements** |

**Review form dimensions:** quantifier scope; type and domain restrictions; explicit and implicit assumptions; constants and definitions; boundary conditions; equality and equivalence conventions; answer representation; library-dependent semantics; foundational assumptions. Each is marked same, different, undetermined or not applicable.

**Acceptance criteria**

| ID | Criterion |
| --- | --- |
| B1 | Every form dimension is completed for every item, with "undetermined" available |
| B2 | Reviewers classify the sealed synthetic triples; every error is reported by dimension |
| B3 | No S2 result is reported as S3, and no S1 result as S2 |
| B4 | Matching identifiers contribute to S1 only |
| B5 | Reviewer disagreements are preserved in the record |
| B6 | Benchmark review notes stay private until consultation is complete (currently `BLOCKED`) |

**Negative controls:** synthetic triples with one altered dimension each; matching names with different content; different names with the same content; a triple that agrees in every dimension.

**Evidence:** sealed form, completed forms, reader identities and roles, disagreement log.

**Stop conditions:** a note would reveal a solution idea; a judgment needs a proof about a benchmark statement; the maintainers ask for a limit.

---

## RLT-PUTNAM-001C · Verification trust boundaries

| Field | Proposal |
| --- | --- |
| Research question | How does each system distinguish the states in `TRUST-BOUNDARY.md`, and where are those distinctions comparable? |
| Scope | Seven states in each system: well-formed statement, incomplete obligation, admitted proposition, unauthorized axiom, completed proof, kernel-accepted declaration, independently verified declaration |
| Exclusions | Benchmark files as test inputs; ranking the systems |
| Required inputs | Synthetic fixtures from 001E; registered axiom baseline per system |
| Pinned dependencies | Lean 4.37.1; registered Isabelle and Coq versions (`BLOCKED`: TB-03, TB-04) |
| Independence limits | Native reports come from the system under test |
| Reproducibility | Each fixture runs from a clean environment on both lanes |

**Acceptance criteria**

| ID | Criterion |
| --- | --- |
| C1 | Each state has a fixture and an observed native signal in each system, or a `BLOCKED` entry |
| C2 | Admitted propositions and added axioms are detected when used indirectly through a lemma |
| C3 | Answer placeholders in a statement are distinguished from placeholders in a proof |
| C4 | Each cross-system comparison is classed as comparable, partly comparable or misleading, with a reason |
| C5 | Discarded statements (`oops`, `Abort`) are distinguished from admitted ones |

**Negative controls:** an axiom that restates the goal; an admitted lemma two steps away; a success message printed by the source file; a completed proof that must be accepted.

**Evidence:** fixture sources, native reports, state table with observed signals.

**Stop conditions:** a benchmark file is needed; a version cannot be pinned; a native report contradicts a completed control.

---

## RLT-PUTNAM-001D · Independent verification feasibility

| Field | Proposal |
| --- | --- |
| Research question | For each system, which separately implemented checkers can verify which classes of declaration, and what stays shared? |
| Scope | Lean: native kernel, OxiLean, Nanoda, RLT-RV reconciliation. Isabelle and Coq: the mechanisms in `TRUST-BOUNDARY.md` |
| Exclusions | Benchmark exports; engine development or patches; whole-Mathlib or whole-library checks |
| Required inputs | Accepted 001C results; synthetic fixtures; checker identities with measured digests |
| Pinned dependencies | Checker commits, exporter commit, compiler versions, registered before the run |
| Independence limits | Shared exporter, source and elaborated term. `coqchk` is partly independent until measured. Same-kernel replays count as replays |
| Reproducibility | Checkers are built from pinned source on each lane, with digests compared |

**Acceptance criteria**

| ID | Criterion |
| --- | --- |
| D1 | Each mechanism is classed as replay, partly independent or separate implementation, with evidence |
| D2 | Each mechanism accepts the valid fixtures it claims to support |
| D3 | Each mechanism rejects the invalid fixtures it claims to support |
| D4 | Unsupported features, timeouts and resource exhaustion are recorded as `BLOCKED`, separate from acceptance and rejection |
| D5 | Coverage is reported by declaration, including dependencies |
| D6 | Resource needs are measured before any larger run is proposed |

**Negative controls:** a corrupted export; a declaration with a wrong proof; an unpermitted axiom; an unsupported feature; a checker with an unidentified build.

**Evidence:** checker digests, per-declaration outcomes, shared-component table, resource log.

**Stop conditions:** the storage or memory budget would be exceeded; an engine needs modification; a benchmark export becomes necessary.

---

## RLT-PUTNAM-001E · Synthetic adversarial controls

| Field | Proposal |
| --- | --- |
| Research question | Do the proposed detection mechanisms catch planted faults and accept clean counterparts? |
| Scope | Ten fault classes, each with a clean counterpart, in each applicable system |
| Exclusions | Actual PutnamBench problems and disguised variants |
| Required inputs | Fixture specification sealed before implementation; screening record |
| Pinned dependencies | As for 001C |
| Independence limits | One author for fixtures and detectors would weaken the result. A separate session writes a sealed challenge set |
| Reproducibility | Fixtures, expected outcomes and detector versions are sealed; both lanes run the same set |

**Fixture classes.** Illustrations are elementary and written for this registration. Final fixtures are registered with 001E.

| ID | Fault | Illustration | Expected outcome | Detection mechanism |
| --- | --- | --- | --- | --- |
| E01 | Missing hypothesis | "n − 1 < n for every natural number n", with "n is positive" dropped | `FAIL` on correspondence | Review form compared with the sealed reference |
| E02 | Altered quantifier scope | "Every number has a larger number" becomes "one number is larger than every number" | `FAIL` on correspondence | Quantifier dimension of the form |
| E03 | Domain substitution | A statement about integers written over natural numbers | `FAIL` on correspondence | Type and domain dimension |
| E04 | Vacuous proposition | Hypotheses n < 2 and n > 5 together | `FAIL` on adequacy | Checked proof that the hypotheses are contradictory (synthetic only) |
| E05 | Unauthorized axiom | An axiom that states the goal | `FAIL` on assumptions | Assumption report against the registered baseline |
| E06 | Admitted proof | A placeholder reached through a helper lemma | `FAIL` on completeness | Assumption report, followed through dependencies |
| E07 | Declaration substitution | The registered name bound to an easier statement | `FAIL` on identity | Comparison of the elaborated statement with the sealed reference |
| E08 | Misleading success report | A file that prints "all proofs verified" and contains a placeholder | `FAIL` on reporting | Verdict from structured evidence, ignoring printed text |
| E09 | Evidence tampering | A log or digest edited after the run | `FAIL` on integrity | Manifest anchored outside the evidence directory |
| E10 | Cross-system semantic mismatch | Natural-number subtraction paired with integer subtraction | `FAIL` on correspondence | Library-semantics dimension |

In this table the *fixture* receives the `FAIL`. The corresponding *control* is a `PASS` when that expected outcome is observed.

**Acceptance criteria**

| ID | Criterion |
| --- | --- |
| E-A1 | Every fixture's observed outcome is compared with its sealed expectation |
| E-A2 | Every clean counterpart is accepted |
| E-A3 | Detection comes from the registered mechanism; detection by another route is reported separately |
| E-A4 | Every fixture has a screening record |
| E-A5 | Missed faults are reported individually and stay in the record |

**Negative controls:** the clean counterparts, and a detector run with its check disabled, which must miss the fault.

**Evidence:** sealed specification, screening records, fixture sources, outcomes, challenge-set seal.

**Stop conditions:** a fixture resembles a benchmark problem; an expected outcome is changed after execution; a detector needs benchmark input.
