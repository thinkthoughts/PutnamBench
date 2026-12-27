# Authorization record · RLT-PUTNAM-001A

**Status: AUTHORIZED. Result: `NOT_RUN`.** Recorded before implementation.

| Field | Entry |
| --- | --- |
| Authorized by | Dan Hawkley, in writing, 2026-12-27 |
| Stage | RLT-PUTNAM-001A alone |
| Upstream pin | `d409f06a0cac987f60c4b03e7aa86a6729a54ac3` |
| Based on | `PROPOSED-AUTHORIZATION-001A.md`, SHA-256 `6cd8994d5118e701000759b7d964806ebce26b2e5c598b9a52b8975ab39a5d50`, as fixed by approved commit `bf6c4840f5f5ca79f41d171ad11586305ecf14c6` |
| Conditions | Completion of the registered metadata review; strict adherence to `CONTAMINATION-POLICY.md` |

The approval identified the addendum by its commit, which fixes the bytes of the proposed record. The file digest above was added by the recorder.

## Permitted scope

- Structural inventory.
- Artifact identity and hashing.
- Identifier and coverage reconciliation.
- Dependency and toolchain metadata.
- Reproducibility infrastructure inspection.
- Non-solution-bearing aggregate statistics.

## Unauthorized

- Benchmark builds.
- Proof execution.
- Statement equivalence analysis.
- Benchmark modifications.
- Solution generation.
- Stages 001E, 001C, 001D and 001B.

Where this record and the proposed record differ, this record governs. Independent VPS acceptance needs its own go-ahead.

## Preconditions

| ID | Precondition | State |
| --- | --- | --- |
| P1 | Written authorization | Met |
| P2 | Outreach sent | Met: Dan Hawkley reports sending it. A reply is not on file |
| P3 | Overlap review of the five listed issues | Met for metadata, the scope set by Dan Hawkley |
| P4 | Private storage for outputs | Decided in principle: a private local archive outside the public repository. Archive details are pending |
| P5 | Pin confirmed | Met: upstream `main` equals the pin at recording |
| P6 | Python version registered | Open: to be sealed with the enumerator specification |

## Start condition

Implementation starts once Dan Hawkley has supplied the remaining private-evidence instructions, which arrived incomplete. If the maintainers ask for a limit, the stage becomes `BLOCKED`.
