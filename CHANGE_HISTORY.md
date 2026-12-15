# CHANGE_HISTORY.md

Newest first. One dated entry per notable change.

## [2026-12-15] — ci: keepalive for the weekly rebuild
- New `.github/workflows/keepalive.yml` (monthly and manual) re-enables `docker-publish.yml` and itself through the GitHub API, so GitHub's 60-day inactivity rule does not silently stop the weekly rebuild.

## [2026-11-20] — docs: README guide for updating running containers
- New "Updating running containers" section in `README.md` (also the Docker Hub overview): `docker pull` does not change a running container; how to recreate with docker compose or plain `docker run`, plus image-specific notes.
- Added a "With Portainer" subsection: pull happens on the stack's Docker host (not the Portainer server); Re-pull image and redeploy for stacks, Recreate with Re-pull for containers, Swarm notes.
- Added what happens when the Portainer host is down (containers keep running; only management via Portainer stops).

## [2026-11-20] — chore: add `updater` skill
- `.claude/skills/updater/SKILL.md`: pull newest upstream tags with `docker build --pull`, smoke-test, trigger `docker-publish.yml` via `workflow_dispatch`, verify on Docker Hub. No code change or commit needed for a plain refresh.
- Manual refresh run the same day published `latest` = nginx 1.31.9 and `stable` = 1.30.7 (amd64+arm64).
- Smoke test now binds a Docker-chosen free port on 127.0.0.1 instead of a fixed `8080`, so it does not fail when that port is in use.

## [2026-10-05] — chore: freeze legacy duplicate Docker Hub repos
- `yohannaftali/yohannaftali-nginx` duplicate `yohannaftali/nginx` and are still pulled by other apps. Added a DEPRECATED overview and short description to each (images untouched, no new pushes) and recorded the policy in `AGENTS.md`. Docker Hub's "Archive repository" setting (web UI) can additionally block pushes.

## [2026-10-05] — chore: categories set
- Docker Hub categories set manually: *Developer tools*, *Web servers* (verified via `scripts/dockerhub_update.py status`).

## [2026-10-05] — chore: apply the MariaDB repo's setup
- `Dockerfile`: `NGINX_VERSION` build arg, OCI labels (kept the existing `github` label and the commented-out logrotate draft).
- `.github/workflows/docker-publish.yml`: matrix `latest`/`stable`, amd64+arm64, weekly + on push + manual, then syncs README to the Hub overview. This rebuilds `latest`, last pushed 2023-09-05.
- `README.md` (renamed from `readme.md` so the workflow path matches on Linux): overview, tags, usage, GitHub source links, maintenance scripts. Replaces the 2-line stub with the wrong Hub URL.
- Added `scripts/` (uv-run Docker Hub helper plus bash/PowerShell wrappers), `.env.example`, `.gitignore`, `CLAUDE.md`, `AGENTS.md`, and `.claude/skills/` (`planner`, `coder`, `tester`, `reviewer`), all adapted from `dockerhub-yohannaftali-mariadb`.
- Docker Hub category still to be set manually in the web UI.

## Earlier
- `Dockerfile` `FROM nginx:latest` with a `github` source label and an unfinished, commented-out logrotate setup; published once as `yohannaftali/nginx:latest` (2023-09-05).
