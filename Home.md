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
