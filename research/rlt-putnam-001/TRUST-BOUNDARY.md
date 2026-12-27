# Verification trust boundaries

This document sets out the distinctions that stages 001C and 001D would test. It rests on the pinned repository, public documentation and general knowledge of the three systems. No checker was run. Tool behaviour is a **hypothesis to confirm** at pinned versions.

## 1. Evidence layers

| Layer | Question it answers | Typical evidence | What it leaves open |
| --- | --- | --- | --- |
| L0 Informal statement | What was asked? | Published text | Any formal meaning |
| L1 Source text | What was written? | File at a commit | Whether it parses |
| L2 Well-formed statement | Does it elaborate? | Elaborator success | Truth, fidelity to L0 |
| L3 Kernel-accepted declaration | Did the kernel accept it? | Build or replay log | Which assumptions it rests on |
| L4 Completed proof | Is it free of placeholders and unregistered axioms? | Assumption report | Kernel correctness, fidelity to L0 |
| L5 Independently verified declaration | Did a separately implemented checker accept it? | Second checker's log, with coverage | Fidelity to L0 |

Fidelity to the informal statement stays open at every layer above L0. It needs human review or a formal correspondence with a reviewed reference.

At the pin, every benchmark file contains an unfinished proof. A successful build therefore supports L2 for the files it covers.

## 2. How each system marks the distinctions

| Distinction | Lean 4 | Isabelle/HOL | Coq |
| --- | --- | --- | --- |
| Well-formed statement | Elaborated `theorem` type | Proposition accepted by the theory processor | `Theorem` statement accepted |
| Incomplete obligation | `sorry`, a warning | Open goal; `sorry` or `oops` | Open goal; `Abort` |
| Admitted proposition | `sorryAx` in the dependencies | `sorry` recorded as an oracle; batch builds need `quick_and_dirty` | `Admitted` creates an assumption |
| Added axiom | `axiom` | `axiomatization` | `Axiom`, `Parameter` |
| Assumption report | `#print axioms` | `thm_oracles` for oracles; axioms need separate inspection | `Print Assumptions` |
| Architecture | Kernel rechecks a proof term | LCF style: theorem values can be built only by the kernel | Kernel rechecks a proof term |
| Portable proof object | Exported declarations | Proof terms, when recording is enabled | Compiled `.vo` files |

`oops` and `Abort` discard the statement, while `sorry` and `Admitted` keep it as usable. A text search that treats them alike would misreport.

### Consequences for PutnamBench as shipped

- **Lean.** An answer slot is defined by `sorry`, so in 352 files the theorem *statement* depends on an admitted constant, in addition to its proof. A checker that rejects `sorryAx` rejects these files, and that rejection is the correct result.
- **Isabelle.** `undefined` is a fixed but unspecified value. A statement about it is well formed, and proving it is a different task from the intended problem.
- **Coq.** Answers are assigned directly, so the admitted part is the proof.

## 3. Foundations and libraries

| Aspect | Lean 4 with Mathlib | Isabelle/HOL | Coq libraries |
| --- | --- | --- | --- |
| Logic | Dependent type theory with proof irrelevance | Classical higher-order logic with type classes | Dependent type theory, constructive core |
| Usual axioms | `propext`, `Classical.choice`, `Quot.sound` | HOL's axioms, including choice | Vary by library; real analysis brings in classical axioms |
| Partial operations | Total, with library default values | Total, with library default values | Library-dependent |
| Real numbers | Mathlib `ℝ` | HOL `real` | Standard library `R`, or MathComp structures |

Coq is two library worlds in this benchmark, MathComp and the standard library with Coquelicot. Correspondence between two Coq files can need the same care as correspondence between languages.

## 4. Independent checkers

An independent implementation means separately written checking code. A second invocation of the same kernel is recorded as a **replay**.

| System | Mechanism | Classification | Known limits |
| --- | --- | --- | --- |
| Lean | Native kernel | Reference | The baseline |
| Lean | Kernel replay, including Lean's own comparison tool in its default mode [1] | Replay | Same kernel; useful against environment tampering |
| Lean | Nanoda [2] | Separate implementation in Rust | Reads `lean4export` output, so the exporter is shared. By default it stops on axioms outside its permitted list. Support for Lean 4.37.1 is unconfirmed |
| Lean | OxiLean [3] | Separate implementation in Rust, "inspired by Lean 4" | Coverage of Mathlib-scale declarations at 4.37.1 is unconfirmed |
| Lean | Lean4Lean [4] | Separate implementation, written in Lean | Compiled and run by Lean; listed for completeness, outside the four options in scope |
| Lean | RLT-RV | Reconciliation of recorded results | Adds no kernel; inherits the limits of its inputs |
| Isabelle | Rebuild from source | Replay | Same kernel |
| Isabelle | Proof-term checker of Nipkow and Roßkopf [5] | Separate, verified checker for the metalogic | Described by its authors as inefficient and used on moderately sized theories. Runs inside Isabelle and needs proof terms |
| Coq | `coqchk` / `rocqchk` [6] | Standalone recheck of compiled files; treated as **partly independent** until its code sharing with the kernel is measured | Shares the file format and theory, and is expected to share kernel code |
| Coq | MetaCoq / MetaRocq checker [7] | Separate, verified checker | Its authors listed modules and template polymorphism as unsupported in 2021, which excluded much of the standard library. Current status is unconfirmed |

### Shared components to record

A claim of independence names what the two routes still share: source text, elaborator, exporter, library definitions, compiler, hardware and operator. Two Lean kernels that agree on one export have checked the same elaborated term, so an elaboration surprise passes both.

## 5. Comparisons that would mislead

| Comparison | Why it misleads | Recorded in its place |
| --- | --- | --- |
| "Accepted in all three systems" as evidence of equivalence | Each kernel judged a different proposition | Three separate L3 results |
| Counting `sorry` and `Admitted` as one measure | Answer slots add `sorry` in Lean only | Obligations and answer slots counted separately |
| Ranking systems by axiom count | Foundations differ | Axioms reported against a per-system baseline |
| `coqchk` beside Nanoda as equal second opinions | Different degrees of code sharing | Independence stated per mechanism |
| A clean build as a verified benchmark | Every proof is a placeholder | L2 only |

## 6. Registered limitations

| ID | Limitation | Status |
| --- | --- | --- |
| TB-01 | Nanoda and OxiLean support for Lean 4.37.1 exports is unconfirmed | `BLOCKED` until tested on synthetic fixtures |
| TB-02 | RLT-RV dependency assessment for Lean 4.37.1 is unconfirmed | `BLOCKED` until confirmed by that programme |
| TB-03 | The repository declares no Isabelle version | `BLOCKED` until a version is confirmed or registered |
| TB-04 | Most Coq library versions are unpinned | `BLOCKED` until a resolved package set is registered |
| TB-05 | Independent checking of Isabelle at HOL-Analysis scale is unproven here | `BLOCKED` |
| TB-06 | MetaRocq coverage of the libraries used is unconfirmed | `BLOCKED` |
| TB-07 | No available mechanism checks a proposition across all three systems | Standing limitation |

## References

1. Comparator, https://github.com/leanprover/comparator
2. Nanoda, https://github.com/ammkrn/nanoda_lib
3. OxiLean, https://github.com/cool-japan/oxilean
4. M. Carneiro, *Lean4Lean*, https://arxiv.org/abs/2403.14064
5. T. Nipkow and S. Roßkopf, *Isabelle's Metalogic: Formalization and Proof Checker*, https://arxiv.org/abs/2104.12224
6. `rocqchk` manual page, https://man.archlinux.org/man/rocqchk.1.en
7. M. Sozeau et al., *Touring the MetaCoq Project*, https://arxiv.org/abs/2107.07670
