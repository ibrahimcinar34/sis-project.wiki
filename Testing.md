# Testing

GoogleTest, two executables built by CMake (`BUILD_TESTS=ON`).

## Unit tests — `sis_unit_tests` (16, no database)
- `ParseId`: accepts positive numbers, rejects `abc`, `0`, `-5`
- `ValidateName`, `ValidateDepartment`, `ValidateEmail`, `ValidateStudent`, `Trim`
- `ConnectionString`: reads the `DB_*` variables
- `ParseArgs`: add command, `--key=value`, unknown command/option, missing required option, missing value / duplicates, update needs at least one field

## Integration tests — `sis_integration_tests` (9, real PostgreSQL)
Each test starts with `TRUNCATE students`, so the order does not matter.
- add + find, list ordered by id
- duplicate id, duplicate email
- update changes only the given fields
- update/delete of a missing id → not found
- delete
- import saves all valid lines
- **import rolls back when one line is invalid** (table stays empty)

## How to run
```bash
./scripts/test.sh
```
Runs both executables in a temporary container on `sis-net`, against a separate database `sis_test`, so real data is never touched. The unit tests also run during `docker build`, and both run in CI.
