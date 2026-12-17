# Branching and workflow

| Branch | Purpose |
|---|---|
| `main` | releases only (protected, changes through pull requests) |
| `develop` | integration branch (protected, changes through pull requests) |
| `feature/*` | one branch per issue, deleted after merge |

## Steps for every task
1. Open an issue with a task list, label and milestone; add it to the project board (Todo).
2. Move the card to **In Progress**, create `feature/<name>` from `develop`.
3. Small commits with prefixes: `feat:`, `fix:`, `test:`, `build:`, `ci:`, `docs:`, `chore:`.
4. Open a pull request into `develop`; the template adds the self-review checklist.
5. Self-review comment on the pull request; wait for CI to be green.
6. Merge, delete the branch, close the issue, move the card to **Done**.
7. Release: pull request `develop` → `main`, tag `v1.0`, CI pushes the image to Docker Hub.

## Milestones
- Setup and planning
- Docker and Bash orchestration
- C++ application, tests and v1.0
