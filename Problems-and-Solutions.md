# Problems and Solutions

| # | Problem | Cause | Solution |
|---|---|---|---|
| 1 | `wsl --install` installed only WSL, no Ubuntu | The distribution download did not run | `wsl --install -d Ubuntu` |
| 2 | Docker needed `sudo` | User not in the `docker` group | `sudo usermod -aG docker $USER` and restart WSL |
| 3 | Docker Hub rejected the username with a hyphen | Docker IDs allow only lowercase letters and digits | Used `omerbezlekfbu` on both GitHub and Docker Hub |
| 4 | App crashed with `free(): double free detected` (#15) | In the shared `libpqxx-7.10` on Ubuntu 26.04 a static object is destroyed twice at program exit (found with gdb in an Ubuntu 26.04 environment; even a minimal program crashed) | Link libpqxx statically (`libpqxx.a`), keep libpq dynamic; runtime image needs only `libpq5` |
| 5 | Old volume path failed with PostgreSQL 18+ | Newer images store data under `/var/lib/postgresql` | Mount the volume at `/var/lib/postgresql` |
| 6 | Readiness could be reported too early on first start | The image runs a temporary server during initialization | `pg_isready -h 127.0.0.1` checks the real TCP listener |
| 7 | Log times were 3 hours behind | The container has no time zone (UTC) | Timestamps are written explicitly as UTC |
| 8 | Database error messages broke log lines | libpq messages contain newlines | Logger joins every entry into one line |
| 9 | Issue #5 did not close automatically | The card had been moved to Done earlier, which already closed the issue | Board updated manually; PR #16 is linked in the issue |

## Lessons learned
- Reproduce a bug in the same environment before guessing (problem 4).
- Make every script check before it creates or removes something – that is what makes it idempotent.
- Keep secrets in `.env` and out of git and the image.
