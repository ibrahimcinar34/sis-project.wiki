# CI pipeline (GitHub Actions)

File: `.github/workflows/ci.yml`. Runs on pushes and pull requests to `main` and `develop`, and on `v*` tags.

| Job | What it checks |
|---|---|
| Shellcheck | `shellcheck -x scripts/*.sh sis` |
| Build and test | installs libpqxx + GoogleTest, CMake build, `ctest` (unit + integration) against a `postgres` service container, then a CLI smoke test (add / list / delete) |
| Docker image | builds the image (needs the first two jobs). On a `v*` tag it logs in to Docker Hub and pushes `linux/amd64` + `linux/arm64` as `:<tag>` and `:latest` |

The Docker Hub login only runs for tags, so normal pull requests do not need secrets. For tags the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` are used.

Every pull request since the CI was added (#22) had to be green before merging.
