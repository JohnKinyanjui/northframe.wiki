# Building and Deployment

Generate code and verify the application:

```sh
north generate
go test ./...
north build -o ./app
```

The deployment artifact is one Go executable containing generated SSR renderers, the router, CSS, browser modules, and public assets. Supply runtime configuration through environment variables or your deployment platform's secret manager.

`north upgrade --check` previews managed changes. `north upgrade` refreshes only `.generated/routes`, validates the application, and restores the previous generated tree if validation fails. It does not rewrite routes, components, services, database files, or dependency versions.

Do not commit `.env`, `.generated/`, `.northframe/`, local databases, compiled executables, or packaged editor artifacts.
