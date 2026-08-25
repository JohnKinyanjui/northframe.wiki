# Getting Started

## Requirements

- Go 1.27 or newer
- Git
- PostgreSQL only when running the Commerce example

Northframe is pre-MVP and is currently installed from source.

```sh
git clone https://github.com/JohnKinyanjui/northframe.git
cd northframe
go build -o "$(go env GOPATH)/bin/north" ./cmd/cli
```

Ensure `$(go env GOPATH)/bin` is on `PATH`, then verify the command:

```sh
north --help
```

## Create an application

```sh
mkdir myapp
cd myapp
go mod init example.com/myapp
north create .
north run
```

Open `http://localhost:8000`. Stop the development server with `Ctrl+C`.

## Main commands

```text
north create .       scaffold the current directory safely
north run            compile, serve, and watch project files
north generate       refresh .generated/routes
north build          build a deployment executable
north upgrade        refresh only Northframe-managed output
north db generate    generate sqlc code
north db migrate     run the application's migrator
north add PACKAGE    add a browser dependency
north lsp            start the language server
```

Next: [[Project Structure]] and [[Routes and Layouts]].
