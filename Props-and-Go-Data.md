# Props and Go Data

The `---` frontmatter is a declarative Go type contract: Go imports followed by `interface Props`.

```north
---
import uuid "github.com/google/uuid"
import models "example.com/app/internal/models"

interface Props {
  ID uuid.UUID
  Users []models.User
  Ready bool
}
---

{if Props.Ready}
  {for user := range Props.Users}
    <p>{user.Name}</p>
  {/for}
{/if}
```

The LSP resolves standard-library, project, and `go.mod` dependency types, offers automatic imports, and supports hover and go-to-definition through nested fields and loop variables.

Executable Go stays in `.north.go` loaders or ordinary Go packages. The compiler generates the matching props struct under `.generated/routes/`; incompatible data fails at Go compile time.

`{Props.Value}` is escaped server-rendered Go data. Browser-owned state uses the separate `{#value}` namespace.
