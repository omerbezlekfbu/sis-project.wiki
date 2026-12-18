# Architecture

## Containers

```
 host (WSL2 Ubuntu 26.04)
   ./sis <command>        ./scripts/*.sh
        │                       │
        ▼                       ▼
 ┌──────────── sis-network (user-defined bridge) ────────────┐
 │                                                           │
 │  sis-app (one per command, --rm)  ──SQL──▶  sis-db         │
 │  omerbezlekfbu/sis-project-app            postgres:latest  │
 └───────────────────────────────────────────────┬───────────┘
                                                 ▼
                                   named volume sis-db-data
                                   (/var/lib/postgresql)
```

| Part | Details |
|---|---|
| Database container `sis-db` | Official `postgres:latest`, credentials from `.env`, data in the named volume `sis-db-data` |
| Application container | Built from the multi-stage `Dockerfile`; started by `./sis` for each command and removed afterwards (`--rm`) |
| Network `sis-network` | Private bridge network; the app reaches the database by its container name `sis-db` (Docker DNS) |
| Volume `sis-db-data` | Keeps the data when containers are removed; deleted only by `reset.sh` |

## Docker image
- **Build stage:** Ubuntu 26.04 + g++, CMake, libpqxx-dev; compiles in Release mode
- **Runtime stage:** Ubuntu 26.04 + `libpq5` only; libpqxx is linked statically
- Runs as the non-root user `sis`; about 42 MB

## C++ code structure

| File | Responsibility |
|---|---|
| `src/main.cpp` | Commands, output, error handling, exit codes |
| `include/cli.hpp`, `src/cli.cpp` | `--key value` option parsing |
| `include/validation.hpp`, `src/validation.cpp` | Input rules |
| `include/student_repository.hpp`, `src/student_repository.cpp` | SQL and transactions (CRUD) |
| `include/config.hpp`, `src/config.cpp` | Database settings from environment variables |
| `include/logger.hpp`, `src/logger.cpp` | Log file |
| `include/student.hpp` | `Student` and `StudentUpdate` structs |

CMake builds a `sis_core` library (everything except `main`) that is used by both the `sis` program and the `sis_tests` test program.

## Database table

```sql
CREATE TABLE IF NOT EXISTS students (
  id          INTEGER      PRIMARY KEY CHECK (id > 0),
  name        VARCHAR(50)  NOT NULL,
  surname     VARCHAR(50)  NOT NULL,
  department  VARCHAR(50)  NOT NULL,
  email       VARCHAR(100) NOT NULL UNIQUE,
  created_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```
