# Project Structure

Northframe uses `web/` as the browser and HTTP presentation boundary:

```text
main.go
web/
  routes/          pages, layouts, actions, and API routes
  components/      reusable typed .north components
  client/          shared browser-only TypeScript
  public/          embedded static assets
internal/          application-private Go packages
services/          business logic
infrastructure/    external integrations
pkg/               reusable application packages
.generated/routes/ protected compiler output
northframe.toml     browser dependency configuration
northframe.lock     exact browser dependency graph
```

Keep handlers and loaders thin. Business rules belong in `services/`, SQL belongs in sqlc query files, and external systems belong in `infrastructure/`.

Never edit or commit `.generated/` or `.northframe/`. Commit `northframe.toml` and `northframe.lock`.
