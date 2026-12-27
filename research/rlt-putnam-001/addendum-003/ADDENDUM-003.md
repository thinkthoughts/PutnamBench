# RLT-PUTNAM-001 · Addendum 003

**Start of 001A: private evidence arrangements and specification seal**

| Field | Value |
| --- | --- |
| Date | 2026-12-27 |
| Decisions by | Dan Hawkley |
| Recorded by | Claude (Anthropic), under Dan Hawkley's direction |
| Follows | Addendum 002, commit `8dcfa5c54be5ada8e75f3c3ec32704a99ac8c25f` |

This is a procedural record and contains no findings.

## 1. Decisions

| ID | Decision |
| --- | --- |
| D-17 | Implementation outputs and detailed evidence stay in a private local archive. A self-contained bundle with a SHA-256 manifest is prepared for Dan Hawkley's independent review and VPS acceptance. |
| D-18 | Only non-sensitive authorization and procedural records go to the public research branch, with `[skip ci]`. |
| D-19 | Work stops after 001A developer reporting. |

These complete the instructions noted as pending in `AUTHORIZATION-001A.md`, so its start condition is met.

## 2. Preconditions closed

| ID | State |
| --- | --- |
| P4 | Met: durable private storage confirmed on a computer controlled by Dan Hawkley, before implementation |
| P6 | Met: Python 3.10 or later, standard library only |

## 3. Specification seal

The specification, synthetic controls, expected control outcomes and predictions were sealed privately before any enumerator was written.

| Item | SHA-256 |
| --- | --- |
| Seal file `SEAL-1.sha256` | `8fbe15a6919962fc72fa33880b9c37adc6467f79a9560341e3630534a7ba2217` |
| Synthetic control repository, Git commit | `fc8f3db52f92d4ef5dc358af65a7f974a66eb07e` |

## 4. Second enumerator

The approved plan has a separate session write the second enumerator from the specification alone. That author is not yet assigned. The recording session may write a cross-check of its own, which will be labelled as the same author's work and will not satisfy the requirement.

## 5. Status at this record

001A is authorized and `NOT_RUN`. Stages 001E, 001C, 001D and 001B are unauthorized and `NOT_RUN`.
