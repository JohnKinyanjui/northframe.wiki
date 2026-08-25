# Editor and LSP

`north lsp` starts Northframe's language server over stdio. The VS Code extension lives under `lsp/vscode` and provides:

- `.north` syntax highlighting and formatting
- compiler diagnostics
- HTML, Emmet, and Tailwind-compatible editing
- TypeScript support inside `<script lang="ts">`
- component and Props completion
- Go package imports and exported type completion
- hover and go-to-definition through Go structs and server loops
- Northframe snippets and server restart commands

Build and install the development extension from `lsp/vscode`, then run **Northframe: Restart Language Server** whenever the `north` executable is rebuilt.

The extension has its own manifest because VS Code requires one; Northframe applications still do not require `package.json`.
