# Architecture

The system has two containers on one private Docker bridge network.

| Part | Image | Role |
|---|---|---|
| `sis-postgres` | `postgres:latest` (official) | Stores the `students` table. Data in the named volume `sis-pgdata`. |
| `sis-app` | `ibrahim34fbu/sis-project-app` (our Dockerfile) | Contains the C++ CLI `sis`. Logs go to the named volume `sis-logs`. |

```
host:  ./sis add ...          ./scripts/*.sh
          | docker exec           | docker CLI
          v                       v
   [ sis-app ] ---- TCP 5432 ----> [ sis-postgres ]      network: sis-net (bridge)
       |                                 |
   volume sis-logs                  volume sis-pgdata
```

## Request flow (example: `./sis add ...`)

1. `./sis` (host wrapper) runs `docker exec sis-app sis add ...`.
2. `main.cpp` parses the arguments (`cli.cpp`) → `UsageError` if wrong.
3. Fields are validated (`validator.cpp`) → `ValidationError` if wrong.
4. A connection is opened with the `DB_*` environment variables (`database.cpp`).
5. `StudentRepository::add` runs the `INSERT` inside a transaction.
6. The result is printed, and the operation is written to the log (`logger.cpp`).

## C++ modules

| File | Responsibility |
|---|---|
| `cli.cpp` | `--key value` parsing, required options per command |
| `validator.cpp` | ID, name, surname, department, email rules |
| `database.cpp` | Connection string from `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` |
| `student_repository.cpp` | All SQL, transactions, error mapping |
| `logger.cpp` | Timestamped INFO / ERROR lines in `SIS_LOG_FILE` |
| `main.cpp` | Connects the parts, maps exceptions to exit codes |

Everything except `main.cpp` is built into the static library `sis_core`, which the test executables also link.
