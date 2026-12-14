## Version 1.0 · 14 December 2026

[GitHub release](https://github.com/muhammedalisakci-04/student-information-system/releases/tag/v1.0) · [Release commit a468a03](https://github.com/muhammedalisakci-04/student-information-system/commit/a468a03d1c26a0563320b8519d54356ecde701c1) · [Tag build](https://github.com/muhammedalisakci-04/student-information-system/actions/runs/49319510654) · [Docker Hub](https://hub.docker.com/r/muhammedalisakci/sis-project-app/tags)

The tagged build passed the C++ validation suite, Bash syntax and ShellCheck, Docker lifecycle tests, eleven PostgreSQL scenarios and the isolated live demonstration. The archive contains the 40 tracked files at the release commit. The launcher and scripts retain their executable modes.

## Verify the public image

Both `v1.0` and `latest` returned the same linux/amd64 manifest without a signed-in account on the release date. Use the version tag for the lab. The latest tag can move in future releases.

```bash
docker pull muhammedalisakci/sis-project-app:v1.0
docker image inspect --format '{{json .RepoDigests}}' muhammedalisakci/sis-project-app:v1.0
docker run --rm --network none muhammedalisakci/sis-project-app:v1.0 --help
```

The published manifest digest is `sha256:9d769d408a2db34081c4f7b1e299e0bacb36ffc17f068a65a1dc23c25c598e2b`. Help runs offline. Student commands require PostgreSQL, so use the [installation guide](https://github.com/muhammedalisakci-04/student-information-system/blob/v1.0/INSTALL.md) to start both containers.

## Check persistence and recovery

Run `bash tests/docker-smoke.sh` from the repository root to check repeated startup, the private bridge and persistent storage. Then run `bash tests/cli-integration.sh` for the database cases and `bash docs/presentation/demo.sh` for the rehearsal. Each script selects a separate test stack.

[Release tracking](https://github.com/muhammedalisakci-04/student-information-system/issues/19) · [Week 3 progress](https://github.com/muhammedalisakci-04/student-information-system/wiki/Week-3-progress)