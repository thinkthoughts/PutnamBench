# Upstream-overlap review (registration)

**Status: REGISTERED. Result: `NOT_RUN`.**

## 1. Question

Which parts of RLT-PUTNAM-001 are already covered by upstream discussion or work, so that RLT can defer, narrow or credit accordingly?

## 2. Priority items

| Issue | Metadata | Overlap classification |
| --- | --- | --- |
| [#353](https://github.com/trishullab/PutnamBench/issues/353) | Not retrieved | `NOT_RUN` |
| [#323](https://github.com/trishullab/PutnamBench/issues/323) | Not retrieved | `NOT_RUN` |
| [#195](https://github.com/trishullab/PutnamBench/issues/195) | Not retrieved | `NOT_RUN` |
| [#330](https://github.com/trishullab/PutnamBench/issues/330) | Not retrieved | `NOT_RUN` |
| [#192](https://github.com/trishullab/PutnamBench/issues/192) | Not retrieved | `NOT_RUN` |

**Access note, 2026-12-27.** The registering session's GitHub API access covers the fork only, so upstream issue metadata was unavailable. Read access through Git showed no pull-request ref for any of the five numbers, and no commit message reachable from the pin cites them. The issue pages were left unopened, because they display body and comment text together with the metadata. No statement is made here about what these issues contain.

The list is a starting point. Further issues or pull requests may be added by number before the review runs.

## 3. Permitted and excluded content

| Permitted | Excluded |
| --- | --- |
| Number, title, state, labels, author, dates, comment count | Proofs, proof sketches, hints and answers |
| Links between issues, pull requests and commits | Attachments, and external links to proofs or solutions |
| File paths changed, without diffs | Diffs of benchmark statements |
| Body or comment text on process, tooling, versions, policy or scope, after screening | Text arguing that a specific statement is true, false or vacuous |

A title can itself disclose a defect or a solution. Such a title is recorded as "withheld" with the issue number.

## 4. Method

1. Retrieve permitted metadata with a field-limited query, so that body text is never fetched in this step.
2. Classify what the metadata alone can settle.
3. Where text is needed, a human reader screens it first. Only passages cleared under section 3 enter the record, as a paraphrase.
4. Classify each item under section 5 and name the affected stages.
5. Record exposures in the log, by date and handling.

## 5. Classifications

| Class | Meaning | Response |
| --- | --- | --- |
| Covered | Upstream work already answers the stage question | Defer to it and credit it |
| Partial | Upstream work answers part of it | Narrow the stage by amendment |
| Related | Shares a topic, with a different question | Cite it |
| Separate | No material overlap found in permitted content | Record the basis |
| Undetermined | Permitted content cannot settle it | Ask the maintainers |

## 6. Acceptance criteria

| ID | Criterion |
| --- | --- |
| OR-1 | Each listed item has retrieved metadata, a retrieval date and a classification, or a `BLOCKED` entry with its reason |
| OR-2 | Each classification names the evidence used and the stages affected |
| OR-3 | The record contains no excluded content |
| OR-4 | A second reader checks each "Covered" and "Separate" classification |
| OR-5 | "Separate" is worded as a limit of what was examined |

**Stop conditions:** excluded content is met; an item needs mathematical judgment about a benchmark statement; upstream asks for a limit.

## 7. Boundaries

The review is read-only: no upstream comment, reaction, issue or pull request. Results stay private while decision D-06 is in force. Its completion authorizes no experimental stage.
