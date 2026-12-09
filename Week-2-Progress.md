# Week 2 – Docker & Bash Orchestration (02.12.2026 – 09.12.2026)

## Goals
- PostgreSQL container, network and volume managed by Bash scripts
- Dockerfile for the C++ application
- Communication between the containers
- start.sh / stop.sh / status.sh, readiness check with pg_isready
- First image on Docker Hub

## Completed
- [x] `.env.example`; real values live in `.env`, which is ignored by git (#6)
- [x] Minimal C++17 CLI (`help`, `version`, `check-db`) built with CMake and libpqxx (#9)
- [x] Multi-stage Dockerfile (Ubuntu 26.04), runs as a non-root user, image size ~42 MB (#4)
- [x] `start.sh`: creates the bridge network and named volume, starts PostgreSQL, waits with `pg_isready`, builds and runs the app (#5)
- [x] `start.sh` is idempotent: the second run reuses the existing network, volume and container
- [x] The app container connects to PostgreSQL over `sis-network` using the container name `sis-db` ("Connection OK")
- [x] `stop.sh` (keeps the volume, safe to run twice) and `status.sh` (#10)
- [x] `push.sh`; image published as `latest` and `v0.1.0`: https://hub.docker.com/r/omerbezlekfbu/sis-project-app (#11)
- [x] All scripts pass `shellcheck`

## Problems & Solutions
- **Crash: `free(): double free detected`** when the app connected to the database (#15).
  Reproduced in an Ubuntu 26.04 environment: even a minimal program crashed at exit, because a static object in the shared `libpqxx-7.10` library was destroyed twice.
  **Fix:** link libpqxx statically (`libpqxx.a`) and keep libpq dynamic; the runtime image now only needs `libpq5`.
- **PostgreSQL 18+ data directory:** newer official images store data under `/var/lib/postgresql`, so the volume is mounted there (the old `/var/lib/postgresql/data` path fails).
- **Readiness during first start:** the image runs a temporary server during initialization, so `pg_isready -h 127.0.0.1` is used to wait for the real TCP listener.

## Next Week (Week 3)
- CRUD commands (add, list, update, delete) with transactions, input validation and logging
- Unit and integration tests (8–10)
- GitHub Actions CI
- `reset.sh`, final README / INSTALL / MANUAL, release `v1.0`