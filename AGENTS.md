# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: records in PostgreSQL. Anything else belongs in another library.
- It may be built on `rattle-framework-store`, `rattle-framework-postgres`, `rattle-framework-base`, and nothing else.
- The tests need PostgreSQL at 127.0.0.1:5432, with a user, password and database that are all `tiny`. The user must be allowed to create a database.
- Never run a save again after its first statement has worked. The answer may be all that was lost.
- **Only a name that `is_table` takes is ever written into SQL.** The contract of `Postgres::open` says so. Everything else is sent as a parameter.
- `README.md` shows `examples/visits.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
