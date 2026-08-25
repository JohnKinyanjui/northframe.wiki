# Client State and Forms

Client state uses TypeScript compiled by Northframe's Go-based toolchain. No Node process or WebAssembly is required.

```north
<script lang="ts">
let open: boolean = false;
let name: string = "";

function toggle(): void {
  open = !open;
}
</script>

<button type="button" on:click={toggle}>Toggle</button>
<section show={#open}>Hello {#name}</section>
<input bind:value={#name}>
```

Use `{Props.Name}` for Go SSR data and `{#name}` for reactive browser state.

Forms work without JavaScript and can be progressively enhanced:

```north
<form method="post" action="/signup" nf-enhance>
  <input name="email" type="email" required>
  <span nf-error="email"></span>
  <button>
    <span nf-idle>Create account</span>
    <span nf-loading hidden>Creating…</span>
  </button>
  <p nf-message></p>
</form>
```

Enhanced forms expose pending, validation, success, error, and completion states while preserving the ordinary POST fallback and CSRF protection.
