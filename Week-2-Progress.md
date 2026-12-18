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
- [x] `start.sh`: bridge network, named volume, PostgreSQL, `pg_isready` wait, image build, app run (#5)
- [x] `start.sh` is idempotent: the second run reuses network, volume and container
- [x] The app container reaches PostgreSQL over `sis-network` by the container name `sis-db`
- [x] `stop.sh` (keeps the volume, safe to run twice) and `status.sh` (#10)
- [x] `push.sh`; image published as `latest` and `v0.1.0` (#11)
- [x] All scripts pass `shellcheck`

## Problems & Solutions
- `free(): double free detected` crash (#15) – fixed by linking libpqxx statically, see [[Problems and Solutions]]
- PostgreSQL 18+ keeps data under `/var/lib/postgresql`, so the volume is mounted there
- `pg_isready -h 127.0.0.1` waits for the real server, not the temporary init server

## Next Week
CRUD, tests, CI, reset.sh, documentation, release v1.0
