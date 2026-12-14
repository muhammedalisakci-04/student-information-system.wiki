## Before class

Run the rehearsal from the repository root on Ubuntu with Docker Engine running. The rehearsal creates a separate stack with fictional records, checks each change and removes the temporary database at the end.

```bash
docker version
bash docs/presentation/demo.sh
```

## What to show

1. Show the two container names, the internal bridge and the named volume with `./scripts/status.sh` after starting the normal stack.
2. Use a disposable database for CRUD. Compare the two student listings when a conflicting update fails. The department and email should both remain unchanged.
3. Stop and start the stack again. Explain why a row survives container removal. Show the row disappearing only after the explicit delete.

## Slow starts and existing data

On a slow virtual machine, run `SIS_DB_WAIT_SECONDS=600 ./scripts/start.sh`. The readiness probe proceeds as soon as PostgreSQL accepts connections. If startup fails, first check Docker status, the configured database user and the password file for that stack. Keep the original password file when reusing its volume. Avoid resetting a database that holds coursework.

[Data model and transactions](https://github.com/muhammedalisakci-04/student-information-system/wiki/Data-model-and-transactions) · [Week 3 progress](https://github.com/muhammedalisakci-04/student-information-system/wiki/Week-3-progress)