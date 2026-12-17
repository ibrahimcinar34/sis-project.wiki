# Database and transactions

## Table
```sql
CREATE TABLE IF NOT EXISTS students (
  id          INTEGER PRIMARY KEY CHECK (id > 0),
  name        VARCHAR(50)  NOT NULL,
  surname     VARCHAR(50)  NOT NULL,
  department  VARCHAR(10)  NOT NULL,
  email       VARCHAR(100) NOT NULL UNIQUE,
  created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
)
```
The table is created by the application (`createSchema`) on first use.

## Transactions (libpqxx)
- Every write uses `pqxx::work`. `tx.commit()` saves; `tx.abort()` (or leaving scope without commit) rolls back.
- Queries with user input use `exec_params` (parameters, no string concatenation → no SQL injection).

## Error mapping
| PostgreSQL / situation | Exception | Exit code |
|---|---|---|
| duplicate `id` or `email` (`unique_violation`) | `DuplicateError` | 2 |
| update / delete of a missing ID | `NotFoundError` | 3 |
| cannot connect (`broken_connection`) | message "Is it running?" | 1 |
| other SQL error | `Database error: ...` | 1 |

## CSV import = all or nothing
`import --file x.csv` reads every line inside **one** transaction. If one line is invalid or a duplicate, the whole transaction is aborted and nothing is saved. `samples/students_bad.csv` demonstrates this; the integration test `ImportRollsBackWhenOneLineIsInvalid` checks it.
