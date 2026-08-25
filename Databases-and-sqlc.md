# Databases and sqlc

Northframe provides opt-in database packages for PostgreSQL, MySQL, and SQLite. Applications compile only the driver they import.

```go
db, err := postgres.Open(databaseURL, database.Pool{
    MaxOpenConns: 16,
    MaxIdleConns: 8,
})
```

Register shared dependencies once with `web.Provide`, then resolve them in loaders and actions with `web.Use[T]` or `web.MustUse[T]`.

Recommended application layout:

```text
internal/db/schema/
internal/db/migrations/
internal/db/query/
internal/db/pb_query/
internal/db/generated/     sqlc output; do not edit manually
cmd/migrator/
```

```sh
north db generate
north db verify
north db migrate
north db status
```

Write SQL in query files, give sqlc queries verb-first UpperCamelCase names, and keep tenant/store filters explicit.
