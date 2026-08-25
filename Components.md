# Components

Reusable components live under `web/components/` and use the same typed Props contract.

```north
---
interface Props {
  Title string
}
---

<section>
  <h2>{Props.Title}</h2>
  <slot />
</section>
```

Use components with PascalCase tags:

```north
<Panel Title={Props.PageTitle}>
  <p>Rendered through the component slot.</p>
</Panel>
```

Northframe checks component names, required props, unknown props, Go types, and whether child content is allowed. Each rendered component instance receives an isolated client-state scope when it contains TypeScript.
