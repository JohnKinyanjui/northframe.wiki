# Northframe

Northframe is an experimental full-stack Go framework for native server-rendered applications with compiled `.north` views, filesystem routing, typed Go props, embedded TypeScript state, forms, components, database tooling, and one-binary deployment.

> Northframe is pre-MVP. This documentation describes the current development build; no stable release or compatibility promise exists yet.

## Start here

- [[Getting Started]]
- [[Project Structure]]
- [[Routes and Layouts]]
- [[Props and Go Data]]
- [[Components]]
- [[Client State and Forms]]
- [[API Routes]]
- [[Databases and sqlc]]
- [[JavaScript Dependencies]]
- [[Editor and LSP]]
- [[Building and Deployment]]
- [[Framework Status and Roadmap]]

## Core idea

Northframe keeps browser-facing code under `web/`, keeps business logic in ordinary Go packages, writes generated output only to `.generated/`, and deploys the result as a Go executable. Applications do not require Node, npm, Deno, SvelteKit, or a JavaScript server runtime.

The source repository and examples live at [github.com/JohnKinyanjui/northframe](https://github.com/JohnKinyanjui/northframe).
