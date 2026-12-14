## Student records

The CLI initializes `public.sis_students` when it first connects. A transaction-scoped advisory lock serializes the first table and index creation. The named volume keeps the table through a restart.

| Column | Rule |
| --- | --- |
| id | Positive BIGINT primary key |
| name, surname | Up to 100 characters each |
| department | Up to 120 characters |
| email | Up to 254 characters, unique ignoring ASCII case |

The CLI rejects empty names and departments, control characters and invalid email addresses. PostgreSQL receives student values as SQL parameters. `list` orders the rows by ID and writes a tab-separated header even when the table is empty.

## Two ways a conflict can occur

* Adding an existing ID skips the insert through `ON CONFLICT (id) DO NOTHING`. The CLI checks the affected row count and returns 4.
* Updating a department together with an email already assigned to another student violates the unique index. The transaction leaves scope before commit, so PostgreSQL retains both original fields. The CLI also returns 4 in this case.

The [database integration run](https://github.com/muhammedalisakci-04/student-information-system/actions/runs/49266186842) compares the full listing before and after the failed update. The [implementation review](https://github.com/muhammedalisakci-04/student-information-system/pull/20/files) includes the SQL, validation, tests and demo.