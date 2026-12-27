# RLT-PUTNAM-001 · Addendum 001

**Phase 0 provisional approval and planning decisions**

| Field | Value |
| --- | --- |
| Date | 2026-12-27 |
| Decisions by | Dan Hawkley |
| Recorded by | Claude (Anthropic), under Dan Hawkley's direction |
| Registration addressed | Commit `13f20dde2befdee51dd549759d7bd29d037354fd` |
| Original manifest SHA-256 | `27f6b36849727cf000688f6679b6ca9e36bde8c6c6e0784b6a55b23502a83607` |
| Upstream pin | `d409f06a0cac987f60c4b03e7aa86a6729a54ac3` (unchanged) |
| Effect | Planning and records only; no experimental stage is authorized |

This addendum is sealed by its own manifest, `MANIFEST-ADDENDUM-001.sha256`. The eight original files keep their exact bytes. Where the two differ, this addendum governs.

## 1. Decisions

| ID | Decision |
| --- | --- |
| D-01 | Phase 0 registration is **provisionally approved**. The approval reports an independent GitHub inspection, which found eight research-only files added and existing benchmark content unmodified. |
| D-02 | The registration commit and its original manifest are preserved unchanged. |
| D-03 | The proposed execution order is approved: **001A → 001E → 001C → 001D → 001B**. Approving the order leaves every stage unauthorized. |
| D-04 | An upstream-overlap review is registered in `UPSTREAM-OVERLAP-REVIEW.md`, limited to metadata and non-solution-bearing content. |
| D-05 | The public registration branch contains **preliminary structural observations**. They are not accepted mathematical findings. |
| D-06 | Those observations are neither expanded nor publicized pending outreach. |
| D-07 | All five experimental stages remain unauthorized and `NOT_RUN`. |
| D-08 | Priorities are maintained as in section 2. |
| D-09 | The contamination policy and the incidental-exposure disclosure are preserved. |
| D-10 | A proposed 001A authorization record is prepared in `PROPOSED-AUTHORIZATION-001A.md`, unexecuted. |
| D-11 | Outreach to George Tsoukalas is handled separately by Dan Hawkley. |

## 2. Stage status

| Order | Stage | Priority | Result | Authorization |
| --- | --- | --- | --- | --- |
| 1 | 001A Inventory and reproducibility | P1 | `NOT_RUN` | UNAUTHORIZED |
| 2 | 001E Synthetic adversarial controls | P1 | `NOT_RUN` | UNAUTHORIZED |
| 3 | 001C Verification trust boundaries | P1 | `NOT_RUN` | UNAUTHORIZED |
| 4 | 001D Independent verification feasibility | P2 | `NOT_RUN` | UNAUTHORIZED |
| 5 | 001B Cross-system statement correspondence | P2 | `NOT_RUN` | UNAUTHORIZED |

## 3. Standing of the Phase 0 observations

The observations in `UPSTREAM-INVENTORY.md` came from reading files and matching text at one pin.

- They describe names, counts, placeholders and declared dependencies.
- They await independent reproduction in 001A.
- They support no conclusion that a benchmark statement is correct, incorrect, or equivalent to another.

While D-06 is in force, new observations stay off public branches. This addendum repeats none of the file-level observations.

## 4. Exposure log continuation

This continues section 5 of `CONTAMINATION-POLICY.md`; the original entries stand.

| Date | Exposure | Consequence |
| --- | --- | --- |
| 2026-12-27 | A web search for the five listed issues returned an excerpt of the PutnamBench paper that showed part of one benchmark statement. No proof or answer was shown | Excerpt left unused; no content carried into these artifacts |

## 5. Erratum

`TRUST-BOUNDARY.md`, reference 7, credits *Touring the MetaCoq Project* to "M. Sozeau et al." The paper has a single author, Matthieu Sozeau. The original file keeps its sealed text and this entry supplies the correction.

## 6. Activity under this addendum

- The original manifest was verified, and the original files were left unmodified.
- Access to metadata for the five issues was attempted (see `UPSTREAM-OVERLAP-REVIEW.md`).
- No benchmark build, evaluation, prover, proof, hint or answer was run or produced.
- No upstream issue, comment, pull request or message was created.
