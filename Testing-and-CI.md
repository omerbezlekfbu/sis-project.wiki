# Testing and CI

## Tests (GoogleTest, 17 in total)

| File | Type | Tests |
|---|---|---|
| `tests/test_validation.cpp` | Unit | ID parsing (valid / invalid), e-mail (valid / invalid), names with Turkish letters, rejected names, whole student |
| `tests/test_cli.cpp` | Unit | Key/value parsing, unknown option, missing value / bad format / duplicates, required options |
| `tests/test_repository.cpp` | Integration (PostgreSQL) | Add and find, duplicate ID and e-mail rolled back, list sorted by ID, partial update, update/delete of a missing student, delete |

- Integration tests use their own table `students_test`, dropped and recreated before each test.
- Without a database they are **skipped**; with `SIS_REQUIRE_DB=1` (CI) they **fail** instead.

Run locally:

```bash
cmake -S . -B build -DSIS_BUILD_TESTS=ON && cmake --build build
DB_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' sis-db)
source .env
DB_HOST=$DB_IP DB_PASSWORD=$POSTGRES_PASSWORD ctest --test-dir build --output-on-failure
```

## GitHub Actions (`.github/workflows/ci.yml`)

Runs on every push and pull request to `main` and `develop`.

| Job | What it does |
|---|---|
| Lint Bash scripts | `shellcheck scripts/*.sh sis` |
| Build and test | Job container `ubuntu:26.04` + service `postgres:latest`; installs dependencies, builds with tests, runs `ctest` |
| Build Docker image | `docker build` and `docker run ... version` (runs after the tests pass) |

All pull requests in Week 3 were merged only after the three jobs were green.
