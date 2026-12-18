# Bash Scripts

All scripts use `set -euo pipefail`, a `trap ... EXIT` that reports failures, read settings from `.env` (with defaults) and pass `shellcheck`. Docker Compose is not used.

| Script | Steps | Idempotent because |
|---|---|---|
| `start.sh` | Check Docker → create network → create volume → start/reuse DB container → wait with `pg_isready` → build image → `./sis check-db` | Each resource is created only if `docker ... inspect` says it does not exist; a running DB is reused, a stopped one is started |
| `stop.sh` | Remove app container, DB container, network | Missing resources are skipped ("not found, skipping"); the volume is kept |
| `status.sh` | Table of containers, network, volume, image; DB readiness | Read-only |
| `reset.sh` | Confirm → `stop.sh` → remove volume → (`--all`) remove image | Missing resources are skipped; `--yes` for non-interactive use |
| `push.sh` | Check image exists → push `:latest` → (optional `vX.Y`) tag and push | Pushing the same layers again is harmless |
| `./sis` | Check DB is running and image exists → `docker run --rm` on `sis-network` with DB settings and log mount | One short-lived container per command |

## Readiness check

```bash
docker exec sis-db pg_isready -h 127.0.0.1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

Tried once per second until `DB_READY_TIMEOUT` (default 30 s). `-h 127.0.0.1` checks the TCP listener, so the temporary server that the image runs during first-time initialization is not mistaken for the real one.

## Configuration

Copy `.env.example` to `.env`. `.env` is in `.gitignore` and `.dockerignore`, so passwords never reach GitHub or the image.
