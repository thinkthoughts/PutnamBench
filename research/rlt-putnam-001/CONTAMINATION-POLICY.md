# Contamination policy

This policy is binding on every stage, person, script and AI session working under `RLT-PUTNAM-001`. It implements the PutnamBench maintainers' request that formal proofs of benchmark problems be discussed with them first and kept out of public settings.

## 1. Prohibited activities

| ID | Rule |
| --- | --- |
| CP-01 | Do not solve any PutnamBench problem. |
| CP-02 | Do not generate complete or partial benchmark proofs. |
| CP-03 | Do not generate proof sketches, solution hints or numerical answers. |
| CP-04 | Do not invoke automated theorem-proving agents on benchmark problems. |
| CP-05 | Do not fill existing proof placeholders. |
| CP-06 | Do not attempt to recover unpublished solutions. |
| CP-07 | Do not modify benchmark statements. |
| CP-08 | Do not publish benchmark-derived proof artifacts. |
| CP-09 | Do not open upstream issues or pull requests without Dan Hawkley's approval. |
| CP-10 | Do not use an actual PutnamBench problem, or a disguised variant of one, as a planted-fault fixture. |

CP-04 covers built-in automation such as Lean's `exact?`, `aesop` and `grind`, Isabelle's Sledgehammer, `try0` and Nitpick, and CoqHammer, when the goal is a benchmark statement. A refutation or counterexample is also a proof about a benchmark statement, so CP-02 covers it.

## 2. BLOCKED rule

An activity with a material contamination risk is recorded as `BLOCKED`. It proceeds only when **both** conditions hold:

1. the maintainers have been consulted, and their answer is on file; and
2. Dan Hawkley has explicitly authorized the activity in writing.

Silence from the maintainers leaves the activity `BLOCKED`.

## 3. Risk register

| ID | Risk | Affects | Handling |
| --- | --- | --- | --- |
| CR-01 | Answers sit beside the statements: in Lean and Isabelle comments, Coq definitions and `putnam.json` | All stages | Scripts emit names, counts and digests; they redact answer slots. Reports carry no answer text |
| CR-02 | AI sessions that read benchmark files may retain or repeat their content in transcripts | A, B | Prefer scripts with aggregate output. Whether AI may read statements at scale is a question for the maintainers |
| CR-03 | Semantic review notes can work as hints, for example by naming the crucial case or bound | B | **BLOCKED** for publication pending consultation |
| CR-04 | Showing that a statement is false or vacuous requires a proof about it | B | **BLOCKED** |
| CR-05 | Formal equivalence proofs between benchmark statements | B | **BLOCKED** |
| CR-06 | Lean exports and compiled files embed statements, and may embed answers | A, D | **BLOCKED** for publication; synthetic fixtures are used in their place |
| CR-07 | Lean CI generates and builds answer-inlined variants on every push | Any push | Registration commits carry `[skip ci]`; fork Actions settings are reviewed before 001A |
| CR-08 | A synthetic fixture could resemble a benchmark problem by accident | C, D, E | Independent authorship plus a recorded screening of every fixture before sealing |
| CR-09 | Public lists of defective statements could steer provers or training data toward them | A, B | Report privately to the maintainers first, with Dan's approval. The Phase 0 inventory lists naming and structural anomalies only, and makes no claim that a statement is mathematically wrong |
| CR-10 | Published proofs elsewhere may appear in search results | All stages | Leave them unopened and record any incidental exposure |

## 4. Synthetic fixture rules

A fixture is admissible when:

1. its author wrote it from elementary mathematics without consulting a benchmark file;
2. it is far simpler than a competition problem, so its truth or falsity is evident on reading;
3. a second person or session screened it against the PutnamBench identifiers and topics, and recorded the result;
4. its expected outcome and detection mechanism were registered before it was run; and
5. it is stored outside the upstream directories, with a digest in the manifest.

## 5. Exposure log

| Date | Exposure | Consequence |
| --- | --- | --- |
| 2026-12-27 | Phase 0 scripts read all statement files locally. Output was limited to names, counts and structural categories | None recorded |
| 2026-12-27 | A web search about benchmark policy returned excerpts from published papers. One showed a benchmark statement with part of a description of its proof; another concerned a corrected statement | Excerpts were left unused; no content was carried into these artifacts |

New exposures are appended with the date and handling.

## 6. Breach procedure

1. Stop the stage.
2. Preserve the evidence privately and keep it off public branches.
3. Tell Dan Hawkley, who decides on maintainer notification.
4. Record the affected criterion as `FAIL` or `BLOCKED`, with the reason.
