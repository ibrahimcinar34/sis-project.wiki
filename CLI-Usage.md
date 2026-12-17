# CLI usage

```bash
./sis add    --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
./sis list
./sis get    --id 1001
./sis update --id 1001 --email ali.yilmaz@school.edu     # only given fields change
./sis delete --id 1001
./sis import --file samples/students.csv
./sis help
./sis version
```

## Validation rules
| Field | Rule |
|---|---|
| id | positive integer |
| name, surname | letters (Turkish letters allowed), spaces, hyphens; length limit |
| dept | short uppercase code, e.g. `CSE` |
| email | `user@domain.tld`, unique |

## Exit codes
| Code | Meaning |
|---|---|
| 0 | success |
| 1 | database or unexpected error |
| 2 | wrong usage, invalid input, duplicate ID/email |
| 3 | student not found |

Full reference: `MANUAL.md` in the repository.
