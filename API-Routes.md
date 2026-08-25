# API Routes

JSON endpoints live inside `web/routes/api`. Keep all methods in one `route.go` until the endpoint genuinely needs splitting.

```text
web/routes/api/products/route.go       /api/products
web/routes/api/users/id_/route.go      /api/users/{id}
```

```go
package products

func GET(ctx *web.Context) error {
    return ctx.JSON(http.StatusOK, map[string]any{"products": products})
}

func POST(ctx *web.Context) error {
    var input CreateProduct
    if err := ctx.DecodeJSON(&input); err != nil {
        return err
    }
    return ctx.JSON(http.StatusCreated, created)
}
```

Supported method functions are `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, and `HEAD`, all receiving `*web.Context`. API folders may export middleware and use the same dependency container, parameters, and controlled error system as pages.
