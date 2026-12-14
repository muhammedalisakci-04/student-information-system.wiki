**Reporting period** 9–18 December 2026

**Blackboard deadline** 18 December 2026

## Implementation

- Adds a PostgreSQL-backed C++ CLI with add, list, update and delete. Input validation, parameter binding and transactions protect the data path. [CLI and database work](https://github.com/muhammedalisakci-04/student-information-system/issues/16)
- Initializes the schema during startup and adds a guarded volume reset and versioned registry publishing. [Docker scripts](https://github.com/muhammedalisakci-04/student-information-system/issues/15)
- Adds CTest validation cases, Docker lifecycle checks and database integration checks. [Verification work](https://github.com/muhammedalisakci-04/student-information-system/issues/17)
- Adds installation instructions, the command reference, presentation slides, a live demonstration and Q&A notes. [Presentation work](https://github.com/muhammedalisakci-04/student-information-system/issues/18)

## Release status

The changes reached `develop` in #20 and `main` in [release PR #21](https://github.com/muhammedalisakci-04/student-information-system/pull/21). The [v1.0 tag checks](https://github.com/muhammedalisakci-04/student-information-system/actions/runs/49319510654) passed on 14 December 2026. Both public Docker Hub tags returned the same image digest. [Release verification](https://github.com/muhammedalisakci-04/student-information-system/wiki/Release-verification)

All 12 issue cards and six original planning cards are in Done. [Issue history](https://github.com/muhammedalisakci-04/student-information-system/issues?q=is%3Aissue%20is%3Aclosed) records the implementation and verification. The [presentation materials](https://github.com/muhammedalisakci-04/student-information-system/tree/v1.0/docs/presentation) include the slides, rehearsal and Q&A. The course deadline is 18 December and the live presentation period is 22–29 December 2026.

[Week 3 pull request](https://github.com/muhammedalisakci-04/student-information-system/pull/20) · [Final milestone](https://github.com/muhammedalisakci-04/student-information-system/milestone/3)
