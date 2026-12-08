**Reporting week** 2–8 December 2026  
**Check-in** 9 December 2026

## Implementation

- The Ubuntu 24.04 multi-stage Dockerfile packages the C++ CLI with a non-root runtime. [Issue #6](https://github.com/muhammedalisakci-04/student-information-system/issues/6) · [PR #10](https://github.com/muhammedalisakci-04/student-information-system/pull/10)
- `start.sh` manages the internal Docker bridge and named volume, starts the official PostgreSQL container and waits for `pg_isready` before starting the CLI container. [Issue #7](https://github.com/muhammedalisakci-04/student-information-system/issues/7) · [PR #12](https://github.com/muhammedalisakci-04/student-information-system/pull/12)
- `stop.sh` stops the stack while retaining the volume. `status.sh` reports container, network and volume status. [Issue #8](https://github.com/muhammedalisakci-04/student-information-system/issues/8) · [PR #11](https://github.com/muhammedalisakci-04/student-information-system/pull/11)
- The check-in instructions cover the Docker smoke test. The application image is public on Docker Hub as `muhammedalisakci/sis-project-app:v0.2.0` and `muhammedalisakci/sis-project-app:latest`. [Issue #9](https://github.com/muhammedalisakci-04/student-information-system/issues/9) · [PR #13](https://github.com/muhammedalisakci-04/student-information-system/pull/13) · [PR #14](https://github.com/muhammedalisakci-04/student-information-system/pull/14) · [Check-in notes](https://github.com/muhammedalisakci-04/student-information-system/blob/develop/docs/week2/check-in.md) · [Docker Hub tags](https://hub.docker.com/r/muhammedalisakci/sis-project-app/tags)

## Verification and status

ShellCheck, Bash syntax checks and the Docker lifecycle test passed on Ubuntu. Repeating `start.sh` reused both containers. The application container ran as a non-root user and authenticated to PostgreSQL over the internal Docker bridge. A test database row survived a stop and restart. [Successful verification run](https://github.com/muhammedalisakci-04/student-information-system/actions/runs/47904678230)

Anonymous access was verified for both image tags. An anonymous `docker pull` followed by `--help` passed on Ubuntu. Student review of the pull requests is pending.

The Week 2 milestone and project board track issues #6 through #9. [Week 2 milestone](https://github.com/muhammedalisakci-04/student-information-system/milestone/2) · [Project board](https://github.com/users/muhammedalisakci-04/projects/1/views/1)
