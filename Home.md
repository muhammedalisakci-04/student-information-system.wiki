## Student Information System

Start with the [v1.0 release](https://github.com/muhammedalisakci-04/student-information-system/releases/tag/v1.0), [installation guide](https://github.com/muhammedalisakci-04/student-information-system/blob/v1.0/INSTALL.md) and [CLI manual](https://github.com/muhammedalisakci-04/student-information-system/blob/v1.0/MANUAL.md).

| Week | Record |
| --- | --- |
| 1 | [Repository, environment and planning](#week-1-progress) |
| 2 | [Docker network, PostgreSQL and persistence](https://github.com/muhammedalisakci-04/student-information-system/wiki/Week-2-progress) |
| 3 | [Student commands, tests and final release](https://github.com/muhammedalisakci-04/student-information-system/wiki/Week-3-progress) |

## Lab references

- [Release verification, Docker image digest and checks](https://github.com/muhammedalisakci-04/student-information-system/wiki/Release-verification)
- [Data model and transactions](https://github.com/muhammedalisakci-04/student-information-system/wiki/Data-model-and-transactions)
- [Running the lab demo](https://github.com/muhammedalisakci-04/student-information-system/wiki/Running-the-lab-demo)
- [Slides, live commands and Q&A](https://github.com/muhammedalisakci-04/student-information-system/tree/v1.0/docs/presentation)
- [Completed milestones](https://github.com/muhammedalisakci-04/student-information-system/milestones?state=closed) · [All project issues](https://github.com/muhammedalisakci-04/student-information-system/issues?q=is%3Aissue)

---

# Week 1 progress

**Reporting week** 25 November–1 December 2026  
**Check-in** 2 December 2026

## Completed work

- Set up the project repository with `main` and `develop`, three Week 1 issues, and a project board for the three-week plan. The Week 1 activity exceeds the five-commit minimum and meets the three-issue and two-pull-request minimums. [Project board](https://github.com/users/muhammedalisakci-04/projects/1) · [Week 1 milestone](https://github.com/muhammedalisakci-04/student-information-system/milestone/1)
- Verified the school-account setup and the local Ubuntu 24.04 development environment for C++, libpqxx, Docker, and ShellCheck. [Setup issue](https://github.com/muhammedalisakci-04/student-information-system/issues/1)
- Prepared the initial README, license, ignore rules, C++17/CMake project, Ubuntu Dockerfile, and Bash start/stop scripts. The student confirmed self-review of both pull requests. [Planning PR #4](https://github.com/muhammedalisakci-04/student-information-system/pull/4) · [Scaffold PR #5](https://github.com/muhammedalisakci-04/student-information-system/pull/5)
- Passed the libpqxx build, Bash syntax and ShellCheck checks, and two Docker smoke runs on Ubuntu 24.04. Both runs removed their temporary containers. [Verification run](https://github.com/muhammedalisakci-04/student-information-system/actions/runs/46477558400)

## Week 2 focus

Run the official PostgreSQL container on a private Docker network with a named volume and a database readiness check. Add the status script and environment configuration before publishing the first Docker Hub image.
