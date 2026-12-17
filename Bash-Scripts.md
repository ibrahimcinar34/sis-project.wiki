# Bash scripts (no Docker Compose)

All scripts: `set -euo pipefail`, a `trap` for errors, settings from `.env` (loaded by `scripts/lib.sh`, with defaults), checked by `shellcheck` in CI.

| Script | Steps |
|---|---|
| `start.sh` | 1) create `sis-net` if missing 2) create volumes if missing 3) start / create `sis-postgres` 4) wait with `pg_isready` (max `DB_READY_TIMEOUT`, default 60 s) 5) build the image (or `--pull` from Docker Hub) 6) run `sis-app`, recreate it only if the image changed |
| `stop.sh` | remove both containers and the network, keep volumes |
| `reset.sh` | asks for confirmation (`-y` skips), runs `stop.sh`, deletes both volumes |
| `status.sh` | containers, network members, volumes, database readiness, image |
| `push.sh v1.0` | checks the tag format, pushes `:v1.0` and `:latest` (multi-arch with buildx when available) |
| `test.sh` | creates `sis_test` if missing, runs unit + integration tests in a temporary container |
| `./sis` | `docker exec` wrapper so CLI commands run inside `sis-app` |

## Idempotency
Every create step checks first (`network_exists`, `volume_exists`, `container_running`, `container_exists`). Running `start.sh` twice gives exit code 0 both times; the second run only reports "already exists / already running".

## Error handling in start.sh
`trap on_exit EXIT`: if any step fails, the half-started app container is removed. The database container and its data are not touched.
