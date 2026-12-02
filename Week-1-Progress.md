# Week 1 – Setup & Planning (25.11.2026 – 02.12.2026)

## Goals
- Create GitHub and Docker Hub accounts with school email
- Set up the development environment
- Create the repository, branches and project board
- Add initial documentation and script skeletons

## Completed
- [x] GitHub and Docker Hub accounts created with school email (`omerbezlekfbu`), 2FA enabled on GitHub
- [x] Development environment: WSL2 + Ubuntu 26.04.1 LTS, Docker 29.10.1, g++ 15.2, CMake 4.2.3, libpqxx 7.10.0, shellcheck 0.11.0
- [x] Repository with `main` and `develop` branches, branch protection enabled (pull request required, no direct push)
- [x] GitHub Projects board, 3 milestones and 6 issues created
- [x] LICENSE, .gitignore, README and folder structure added (closes #1)
- [x] `start.sh` and `stop.sh` skeletons added, shellcheck clean (closes #2)

## Decisions
- **WSL2** instead of a virtual machine or dual boot: lighter, and Docker runs natively on the Linux side
- **Git Flow-like branching:** `feature/*` → `develop` (via pull request) → `main` (releases)
- **Merge commits** instead of squash merges, to keep the full commit history
- Docker Hub usernames can only contain lowercase letters and digits, so both accounts use `omerbezlekfbu`

## Problems & Solutions
- `wsl --install` installed only the WSL platform → fixed with `wsl --install -d Ubuntu`
- Docker commands required `sudo` → added the user to the `docker` group and restarted WSL

## Next Week (Week 2)
- Dockerfile for the C++ application (#4)
- PostgreSQL container, network, volume and `pg_isready` check in `start.sh` (#5)
- `.env.example` for configuration (#6)
- `status.sh` and first Docker Hub image push