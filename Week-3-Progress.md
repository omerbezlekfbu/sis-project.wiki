# Week 3 – C++ Application, Testing, CI, Documentation (09.12.2026 – 18.12.2026)

## Goals
- CRUD with libpqxx, transactions, error handling, input validation, logging
- Unit and integration tests, GitHub Actions CI
- reset.sh, final push.sh, final documentation, release v1.0

## Completed
- [x] CRUD commands `add`, `list`, `get`, `update`, `delete` with parameterized queries (#18)
- [x] Every write in a transaction; duplicate ID / e-mail and errors roll back
- [x] Input validation (ID, name with Turkish letters, department, e-mail) and exit codes 0 / 1 / 2
- [x] Logging to `logs/sis.log` (UTC timestamps, one line per entry)
- [x] `./sis` wrapper: runs each command in a short-lived container with the host user ID
- [x] 17 GoogleTest tests: 11 unit + 6 integration against PostgreSQL (#19)
- [x] GitHub Actions CI: shellcheck, build + tests in Ubuntu 26.04 with a PostgreSQL service, Docker image build – green (#20)
- [x] `reset.sh` with confirmation, `--yes` and `--all` (#21)
- [x] README (CI badge, Docker Hub link, architecture), INSTALL, MANUAL (#22)
- [x] Version 1.0.0, develop merged into main, release tag `v1.0`, image `omerbezlekfbu/sis-project-app:v1.0` (#23)

## Decisions
- **Repository layer + RAII transactions:** `pqxx::work` is committed only at the end; any exception before `commit()` rolls back automatically
- **Separate test table** (`students_test`) so tests never touch real data; `SIS_REQUIRE_DB=1` in CI so integration tests cannot be skipped silently
- **CI runs in `ubuntu:26.04`**, the same base as the Dockerfile and the development machine
- **GitHub CLI (`gh`)** used for pull requests, reviews, merges and the release

## Final Activity
- 23 issues, 14 pull requests (each with a self-review), CI green on every Week 3 pull request, release v1.0
