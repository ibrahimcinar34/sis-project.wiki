# Progress log

## 17.12.2026
- Repository recreated with a clean history: initial commit on `main`, `develop` branch, both branches protected.
- 12 issues with labels and 3 milestones; project board "SIS Term Project".
- Work merged into `develop` through pull requests #13–#23: PR template, CMake, validation, logging, repository with transactions, CLI, tests, Dockerfile, Bash scripts, CI, documentation.
- CI green on the CI and documentation pull requests (shellcheck, build + 25 tests, Docker image).
- Docker Hub image `ibrahim34fbu/sis-project-app` built for amd64 + arm64; the amd64 image was pulled and the tests ran inside it.
- Release v1.0: pull request #24 (develop → main, CI green), tag `v1.0`, GitHub release. CI on the tag pushed `ibrahim34fbu/sis-project-app:v1.0` and `:latest` (amd64 + arm64).

## 18.12.2026
- Presentation slides added (issue #25, pull request #26) and brought to `main` with pull request #27; CI green.
- Demo commands checked before the presentation: `./sis import samples/students_bad.csv` (exit code 2, rollback, nothing saved) and `./sis logs`.
- Project folder zipped for the Blackboard submission.
- Checked the project against the assignment rules (issue #28, pull requests #29 and #30): error trap added to `status.sh` and `./sis`, References section in README, technical decisions written in issues #5–#10.
- Demo rehearsal from a clean state found two problems, both fixed: `start.sh` recreated the app container on the second run because BuildKit attestations changed the image ID (issue #31, pull requests #32/#33), and demo step 8 failed name validation before the duplicate ID check (issue #34, pull requests #35/#36).
