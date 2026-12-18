# Demo Script (presentation, about 5 minutes)

Preparation: `cd ~/projects/sis-project`, terminal font large, browser tabs open (repository, Actions, Docker Hub, release v1.0).

## 1. Clean start (idempotent orchestration)
```bash
./scripts/reset.sh --yes        # start from zero
./scripts/start.sh              # network, volume, PostgreSQL, pg_isready, build, "Connection OK"
./scripts/start.sh              # second run: "already exists / already running"
./scripts/status.sh
```
Explain: private bridge network, named volume, `pg_isready`, no Docker Compose.

## 2. CRUD
```bash
./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
./sis add --id 1002 --name "Ömer Faruk" --surname Çelik --dept "Computer Eng" --email omer@school.edu
./sis list
./sis update --id 1001 --email ali.yilmaz@school.edu
./sis get --id 1001
./sis delete --id 1002
./sis list
```

## 3. Error handling, validation, transactions
```bash
./sis add --id 1001 --name Veli --surname Kaya --dept EE --email veli@school.edu   # duplicate -> rolled back
./sis add --id 1003 --name Veli --surname Kaya --dept EE --email bad-email         # invalid input
./sis delete --id 9999                                                             # not found
./sis add --id 1003 --name Veli                                                    # usage error (exit 2)
cat logs/sis.log
```

## 4. Data persistence
```bash
./scripts/stop.sh               # containers and network removed, volume kept
./scripts/start.sh
./sis list                      # Ali is still there
```

## 5. GitHub and Docker Hub
- Actions tab: green CI (shellcheck, 17 tests with PostgreSQL, Docker build)
- Docker Hub: `omerbezlekfbu/sis-project-app` with `v1.0` and `latest`
- Release `v1.0`, project board, pull requests with self-reviews, this wiki

## Possible questions
- *Why is libpqxx linked statically?* → [[Problems and Solutions]] #4
- *What makes start.sh idempotent?* → [[Bash Scripts]]
- *How is rollback guaranteed?* → `pqxx::work` commits only at the end; an exception destroys it without commit
