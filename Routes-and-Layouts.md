# Routes and Layouts

Every route directory can contain `page.north`, its Go sidecar `page.north.go`, and optional `page.css`.

```text
web/routes/page.north                 /
web/routes/auth/page.north            /auth
web/routes/users/id_/page.north       /users/{id}
web/routes/files/path__/page.north    /files/{path...}
```

Read dynamic parameters with `ctx.Param("id")`.

The root `web/routes/layout.north` owns the document and must contain `<head>`, `<body>`, and `<slot />`. Nested route directories may add layouts; Northframe composes them from the page outward.

Sidecars provide server data and actions:

```go
func Page(ctx *web.Context) (generated.PageProps, error) { /* ... */ }

func PageActions() []web.Action {
    return []web.Action{
        web.Post("", save),
        web.Post("invite", invite),
        web.Post("/signup", signup),
    }
}
```

Use layout middleware for authentication, permissions, CSRF, and other policies inherited by descendant routes.
