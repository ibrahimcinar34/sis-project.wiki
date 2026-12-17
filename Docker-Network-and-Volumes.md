# Docker network and volumes

## Network: `sis-net`
- Created by `start.sh` with `docker network create --driver bridge sis-net` (only if it does not exist).
- Both containers join it. Docker's embedded DNS resolves the name `sis-postgres`, so the app uses `DB_HOST=sis-postgres`.
- PostgreSQL's port 5432 is **not published** to the host (`-p` is not used). Only containers on `sis-net` can reach the database.

## Volumes
| Volume | Mounted at | Content |
|---|---|---|
| `sis-pgdata` | `/var/lib/postgresql` | Database files |
| `sis-logs` | `/var/log/sis` | Application log `sis.log` |

`postgres` 18+ keeps its data under `/var/lib/postgresql/<version>/`, so the volume is mounted on `/var/lib/postgresql`, not on `.../data` as in older guides.

## What happens to the data
| Command | Containers | Network | Volumes (data) |
|---|---|---|---|
| `stop.sh` | removed | removed | **kept** |
| `start.sh` again | recreated | recreated | reused, data still there |
| `reset.sh` | removed | removed | **deleted** |

## Image
Multi-stage `Dockerfile`:
- **build stage**: compiler, CMake, libpqxx-dev, GoogleTest; builds and runs the unit tests (a failing test stops the build).
- **runtime stage**: only the runtime libraries and the binaries; runs as the non-root user `sis`.
