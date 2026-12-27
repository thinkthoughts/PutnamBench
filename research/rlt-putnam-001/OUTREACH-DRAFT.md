# Outreach draft

**Status: DRAFT, UNSENT.** Sending requires Dan Hawkley's approval. The address is the one published in the PutnamBench README.

---

**To:** George Tsoukalas (george.tsoukalas@utexas.edu)

**Subject:** Statement integrity across Lean, Isabelle and Coq in PutnamBench

Dear George,

Thank you for PutnamBench, and for keeping it current: the 2026 problems and the recent Rocq corrections were both in place when we read the repository this weekend. Your README asks people to talk with you before working with the problems formally, so I am writing before starting anything.

I lead RLT, an independent research effort on verification. We study how to keep four things distinct: a mathematical statement, its formal version, a checked proof, and the record of the check. PutnamBench is a rare case where many of the same problems are stated in three systems, and I would like to propose a study of how well those statements correspond and what each system's checking does and does not establish.

We will not write proofs, sketches, hints or answers for any benchmark problem, and we will not run provers on them. Our tests of checking tools would use small synthetic examples that we write ourselves, unrelated to Putnam problems. So far we have only read the repository and written a plan. AI tools helped with both, under my direction.

A few answers would help us stay within your wishes:

1. Our plan, on a branch of our public fork, includes a short inventory: file counts, language coverage and a few files whose theorem name differs from the file name. Are you comfortable with that being public, and with a fuller version later?
2. How would you like to hear about possible statement problems?
3. Are you comfortable with reviewers, or AI tools, comparing statements across languages if their notes stay private?
4. Which Isabelle and Coq package versions do you treat as the reference?

If you have other limits in mind, we will follow them. There is no expectation of collaboration or review on your side, and a short reply to any one of these questions would already be useful.

With thanks,

Dan Hawkley
RLT
https://github.com/thinkthoughts
