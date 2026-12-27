# Upstream inventory (Phase 0 observations)

Observed on 2026-12-27 at `d409f06a0cac987f60c4b03e7aa86a6729a54ac3`, by reading files and Git metadata.

**Evidence labels**

- **Observed**: read directly from the pinned repository.
- **Lexical**: counted by text matching, after removing comments where relevant. These counts are provisional, and 001A would reproduce them with a registered tool.
- **Upstream-reported**: stated by upstream and repeated here without verification.

## 1. Commit identity and divergence

| Item | Value |
| --- | --- |
| Upstream `main` | `d409f06a0cac987f60c4b03e7aa86a6729a54ac3` |
| Fork `main` | `d409f06a0cac987f60c4b03e7aa86a6729a54ac3` |
| Root tree | `5ead6db8c62b4b805adc6a4d8043a62fa83979ca` |
| Pinned commit | 2026-12-27 11:53:06 -0500, merge of upstream PR #383 |
| Divergence | 0 ahead, 0 behind: the fork is synchronized |
| Commits reachable from the pin | 1,051 |
| Branches | Upstream has 42; the fork had only `main` before this registration |
| Tags | None upstream |

The fork was left as found: no sync, reset or overwrite.

**The pin is fresh.** Three merges landed on the day of registration: a Lean and Mathlib upgrade to v4.37.1 (#381), the 2026 competition problems (#384), and corrections to Rocq statements (#383). Published evaluations may refer to earlier states.

## 2. Structure

| Path | Git tree | Contents |
| --- | --- | --- |
| `lean4/` | `bba64a7cdb7d222fa6e28cf0b4d67898fa9e5897` | 684 files in `src/`, Lake project, docstring checker, three scripts |
| `isabelle/` | `993e8a3630dfa37c9f280bc76d87aeffdcb62d56` | 640 theory files at the top level, two scripts |
| `coq/` | `1740bd15308f47728adaad0d2e83abd83d0bf2d0` | 412 files in `src/`, `setup.sh` |
| `informal/` | `1bd1604cbec556390b8f220a415e703f4f00fbe7` | `putnam.json`, README |
| `docs/` | `6101a0438501029a23419fffd8e6443a695f2803` | Website, leaderboard, `results.json` |
| `.github/` | `693c0876772dd24261999f8451b7763542b551f1` | One workflow, `lean.yml` |

The repository tracks 1,776 files.

## 3. Toolchains and dependencies (observed)

| System | Declared | Pin quality |
| --- | --- | --- |
| Lean 4 | `leanprover/lean4:v4.37.1`; Mathlib `v4.37.1` at `58f6e1abecd1dd1ec62c854c5c1d0aa266502bcf`; eight further packages in `lake-manifest.json` | Strong: every package is pinned to a revision |
| Coq | `coq/setup.sh` pins Coq 8.18.0, OCaml 5.1.1 and Coquelicot 3.3.1; the README says ">= 8.18" | Partial: MathComp, stdpp, Coqtail, GeoCoq and others carry no version |
| Isabelle | Imports from `Complex_Main` and HOL sessions | None found: no Isabelle version, session `ROOT` file or heap specification |

Lean files import all of Mathlib. By lexical count, 201 Coq files mention MathComp and 211 use other libraries, chiefly the standard library with Coquelicot.

Input digests (SHA-256):

```
70875ff3eb8701c03c46545826cc8467b73273c77b40ac8a4c9eaa6feaa7df44  lean4/lean-toolchain
0d1f6087e8d5a41e15a767f0d5d0a0f35cd158e0ca3ab4729973bea10f8cbd75  lean4/lakefile.lean
4a700097d91546864b21bafcdd1fb0ad4d9b72f5976dbfe38283b2956c3731b6  lean4/lake-manifest.json
3a818959745491c116009a8e32121d6c5e143b30798a4b8a4c0438a032cd816f  coq/setup.sh
192194cbf2c0a7ae56cd9b90b17cfff48d18b54b7c38e6ae74d47116dac35ac4  informal/putnam.json
604292aac13ac7cc4862d315d08cba8b8dcf267704d1e7f0e2d1e5a8e52ac733  README.md
2b6debaaa28b914a8e99fe5a12a2c0d0a68b6e514c39418404ee2afe76a3cb4f  .github/workflows/lean.yml
```

## 4. Counts

| Language | Upstream-reported | Files (observed) | Years covered (observed) |
| --- | --- | --- | --- |
| Lean 4 | 684 | 684 | 1962–2026 |
| Isabelle | 640 | 640 | 1962–2023 |
| Coq | 412 | 412 | 1962–2023 |
| **Total** | **1,736** | **1,736** | |

File counts agree with the README. A file count leaves open whether each file states the problem its name indicates.

The README's "1962–2026" describes Lean and the informal statements. Isabelle and Coq end at 2023.

### Language coverage by file identifier (lexical)

| Coverage | Identifiers |
| --- | --- |
| Lean, Isabelle and Coq | 410 |
| Lean and Isabelle only | 230 |
| Lean only | 44 |
| Coq only | 2 (`putnam_1987_a3`, `putnam_1996_a1`) |
| Informal statement only | 1 (`putnam_1997_a1`) |

### Counts elsewhere in the repository

| Source | Figure | Compared with |
| --- | --- | --- |
| `docs/index.html` | 412 Coq in one passage, 417 in another | 412 files |
| `docs/leaderboard.html` | 672 Lean problems, 346 with an answer placeholder | 684 files, 352 with an answer slot |
| README category table | For example, algebra 254, probability 12 | `putnam.json` tags: algebra 256, probability 16. Seven of nine categories differ |

The leaderboard says some problems were added after the original release and that earlier results were not rerun on them. The 12 problems from 2026 equal the difference between 684 and 672.

## 5. Identifiers and metadata

- File names follow `putnam_<year>_<session><number>`. The 2026 files use sessions `a` to `d` with numbers 1 to 3; other years use `a` and `b`. `lean4/scripts/generate_files_by_year.py` matches only `[ab][1-6]`.
- `informal/putnam.json` holds 685 entries with unique names. Each has `problem_name`, `informal_statement`, `informal_solution` and `tags`; 351 record a solution and 334 record `None.`

### Identifier anomalies (lexical)

The formal name declared inside these files differs from the file name:

| File | Declares | Consequence for enumeration |
| --- | --- | --- |
| `coq/src/putnam_1968_a1.v` | Theorem `putnam_1968_b1` | No Coq file is named `1968_b1` |
| `coq/src/putnam_1979_a6.v` | Theorem `putnam_1979_b6` | Same theorem name as `putnam_1979_b6.v` |
| `coq/src/putnam_1994_b3.v` | Theorem and definition named `putnam_1993_b3` | No Coq file is named `1993_b3` |
| `coq/src/putnam_2018_b1.v` | Answer definition `putnam_2018_b4_solution` | Label differs from the file and the theorem |
| `coq/src/putnam_1970_b5.v` | Theorem `putnam_1970_b5_solution` | Looks like an answer slot to name-based tools |
| `isabelle/putnam_1980_b3.thy` | Theorem `putnam_1980_a3` | Same theorem name as `putnam_1980_a3.thy` |
| `isabelle/putnam_2023_a6.thy` | Theory `Scratch` | Theory name differs from the file name |

Which label is right in each case is an open question. Phase 0 read names and made no judgment about content.

Two further anomalies:

- `isabelle/putnam_1990_b4.thy` uses `putnam_1990_b4_solution` in its theorem, and the file contains no definition of that name.
- `putnam_2025_b1` has a recorded informal solution and its Lean file has no answer slot.

## 6. Informal-to-formal correspondence

| Mechanism | Coverage | Limit |
| --- | --- | --- |
| Shared file identifier | All three languages | A naming convention, with the anomalies above |
| Lean docstring equal to `putnam.json` text, checked by `check_docstrings` | Lean only | Compares text with text; the formal statement is outside the check |
| Conversion scripts | All three | Written for older layouts, such as `batch*.v` and `_filled.thy`, that are absent at the pin |

From reading `check_docstrings.lean`:

- It reports a missing formalization and still succeeds, so `putnam_1997_a1` produces no failure.
- It iterates over JSON entries, so a formal file without a JSON entry goes unreported.
- When a docstring is missing it writes one into the source file. A future run needs a disposable copy.

## 7. Unfinished proofs and answers

| System | Unfinished proof | Files | Answer slot | Slots |
| --- | --- | --- | --- | --- |
| Lean 4 | `sorry` | 684 of 684 | `abbrev …_solution := sorry`, with the answer in the following comment | 352 |
| Isabelle | `sorry` | 640 of 640 | Usually `definition` (one `fun`) equal to `undefined`, with the answer in a comment | 324 |
| Coq | `Admitted` | 412 of 412 | `Definition …_solution := …`, with a term assigned directly | 205 |

Observations that matter for later stages:

- **Answer handling differs by system.** As shipped, Lean and most Isabelle files hide the answer from the checker behind a placeholder. Coq files give it in the definition. "The statement as shipped" is therefore a different task in Coq.
- **Three Isabelle answer definitions carry a term in place of `undefined`:** `putnam_1988_a4`, `putnam_2008_b3` and `putnam_2023_a6`.
- **Answers are present in the repository** in all three languages and in `putnam.json`. This is a contamination surface for any tool that reads the files.
- Lean and Isabelle scripts produce answer-inlined variants by text substitution. Those variants are absent from the tree at the pin, and Lean CI generates and builds them.

## 8. Build and evaluation infrastructure

- Lean CI (`lean.yml`) runs on every push and pull request. It fetches the Mathlib cache, builds the files, checks docstrings, inlines answers and builds again.
- No CI was found for Isabelle or Coq.
- No proof-evaluation harness, axiom audit, independent checker or cross-language comparison was found.
- `docs/results.json` holds 54 leaderboard entries. The leaderboard asks that results name the benchmark commit, any modified inputs and the answer-faithfulness review procedure.

## 9. Upstream's own statement corrections

Statement integrity is already an active upstream concern. PR #383, merged at the pin, is titled as fixing 95 Rocq statements. Its commits divide them as follows (upstream-reported):

| Reported defect | Statements |
| --- | --- |
| Does not compile | 9 |
| False as written | 70 |
| Vacuous or trivially true | 13 |
| Leaves out part of the problem | 3 |

These categories support the 001E fixture classes. They also show that the maintainers and community may already cover part of this research. Open upstream issues and pull requests were outside this session's access and still need review for overlap.

## 10. License boundaries

| Material | License found |
| --- | --- |
| `lean4/`, `isabelle/` | Apache-2.0 (`LICENSE` in each directory) |
| `coq/` | MIT (`coq/LICENSE`) |
| `informal/` | No license file; the README says the statements are available "with permission from the MAA" |
| `docs/` | `docs/README.md` states CC BY-SA 4.0 and is inherited from the Nerfies website template |
| Repository root | No license file |

RLT artifacts cite informal statements by identifier and leave their text in place.

## 11. Maintainer policy (upstream README)

- People are asked to refrain from writing formal proofs of the problems, to reduce contamination.
- Anyone who wishes to write proofs is asked to talk with the maintainers first.
- Proofs must be kept out of public settings, including as confirmation of leaderboard results.
- Mistakes may be reported as repository issues; leaderboard requests go privately to the maintainer.

No `CONTRIBUTING` file was found.

## 12. Reproducing the main counts

Run from the repository root at the pin. These commands read files only.

```bash
git ls-files 'lean4/src/*.lean' | wc -l        # 684
git ls-files 'isabelle/*.thy' | wc -l          # 640
git ls-files 'coq/src/*.v' | wc -l             # 412
grep -c '"problem_name"' informal/putnam.json  # 685
git grep -lw sorry -- lean4/src | wc -l        # 684
git grep -lw sorry -- 'isabelle/*.thy' | wc -l # 640
git grep -lw Admitted -- coq/src | wc -l       # 412
git grep -lE 'abbrev +putnam_[0-9]{4}_[a-d][1-6]_solution' -- lean4/src | wc -l               # 352
git grep -lE '(definition|fun) +putnam_[0-9]{4}_[a-d][1-6]_solution' -- isabelle | wc -l      # 324
git grep -lE 'Definition +putnam_[0-9]{4}_[a-d][1-6]_solution' -- coq/src | wc -l             # 205
```
