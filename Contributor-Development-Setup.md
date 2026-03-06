# Development Setup

> **Difficulty:** 🟢 Beginner | **Time:** 🎯 10 minutes

Guide contributors through setting up their development environment for working on the Go Fiber Template.

## Overview

This guide walks you through setting up a complete development environment for contributing to the Go Fiber Template. You'll install dependencies, configure the database, and set up development tools for a productive workflow.

## Prerequisites

Before starting, ensure you have the following installed:

- **Go 1.21** or later ([Download](https://go.dev/dl/))
- **PostgreSQL 14+** ([Download](https://www.postgresql.org/download/))
- **Git** ([Download](https://git-scm.com/downloads))
- **Docker** (optional, for containerized development) ([Download](https://docs.docker.com/get-docker/))

### Verify installations

```bash
go version    # Should be go1.21 or later
psql --version # Should be 14 or later
git --version
docker --version  # Optional
```

## Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:

```bash
git clone https://github.com/YOUR_USERNAME/go-fiber-template.git
cd go-fiber-template
```

3. **Add the upstream remote** (for syncing changes):

```bash
git remote add upstream https://github.com/tommynurwantoro/go-fiber-template.git
```

## Local Development Setup

### Step 1: Install Dependencies

Install Go dependencies:

```bash
go mod download
```

### Step 2: Configure Environment

Copy the example environment file and customize it:

```bash
cp .env.example .env
```

Edit `.env` with your local settings:

```bash
# ONLY ADD THE VARIABLES IF YOU WANT TO
# OVERRIDE THE DEFAULT VALUES IN THE config.yaml FILE

# server configuration
APP_NAME=app
APP_VERSION=v1.0.0
APP_PORT=8888

# Env value : production || development
ENVIRONMENT=development

# database configuration (used by app and migrations)
DATABASE_HOST=localhost
DATABASE_NAME=fiberdb
DATABASE_USER=postgres
DATABASE_PASSWORD=changemeinproduction

# JWT configuration
JWT_SECRET=changemeinproduction

# SMTP configuration
SMTP_HOST=localhost
SMTP_PORT=587
SMTP_USERNAME=changemeinproduction
SMTP_PASSWORD=changemeinproduction
SMTP_FROM=support@yourapp.com

# OAuth2 configuration
GOOGLE_CLIENT_ID=yourapps.googleusercontent.com
GOOGLE_CLIENT_SECRET=thisisasamplesecret
REDIRECT_URL=http://localhost:8888/v1/auth/google-callback
```

**Important:** For local development, change `DATABASE_HOST` from `postgresdb` (Docker) to `localhost`.

### Step 3: Set Up Database

Create the PostgreSQL database:

```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE fiberdb;

# Exit psql
\q
```

Or use the createdb command:

```bash
createdb -U postgres fiberdb
```

### Step 4: Run Migrations

Apply database migrations to create the required tables:

```bash
make migrate-up
```

If you need to rollback migrations:

```bash
make migrate-down
```

## Development Tools

The project includes several development tools for a better workflow.

### Air - Hot Reload

**Air** automatically rebuilds and restarts your application when code changes.

**Installation:**

```bash
go install github.com/air-verse/air@latest
```

**Usage:**

```bash
air
```

Air uses the configuration in `.air.toml`. Key settings:

- **Watched extensions:** `.go`, `.tpl`, `.tmpl`, `.env`
- **Build output:** `./tmp/main`
- **Excludes:** `_test.go` files, `assets`, `tmp`, `vendor`

### golangci-lint - Linting

**golangci-lint** runs multiple Go linters for code quality.

**Installation:**

```bash
# Binary installation
curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh -s -- -b $(go env GOPATH)/bin

# Or via go install (Go 1.22+)
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

**Usage:**

```bash
make lint
```

Or run directly:

```bash
golangci-lint run
```

### gotestsum - Test Output

**gotestsum** provides formatted, readable test output.

**Installation:**

```bash
go install gotest.tools/gotestsum@latest
```

**Usage:**

```bash
make testsum
```

## IDE Setup

### VS Code Recommendations

Install these extensions for Go development:

1. **Go** (golang.go) - Official Go extension with IntelliSense, debugging, and testing
2. **Test Explorer UI** (littlefoxteam.vscode-python-test-adapter) - Test discovery and running
3. **GitLens** (eamodio.gitlens) - Git supercharged
4. **Thunder Client** (rangav.vscode-thunder-client) - API testing (alternative to Postman)

#### Recommended VS Code Settings

Create `.vscode/settings.json`:

```json
{
  "go.useLanguageServer": true,
  "go.formatTool": "goimports",
  "go.lintTool": "golangci-lint",
  "go.lintOnSave": "package",
  "go.testFlags": ["-v"],
  "go.testTimeout": "30s",
  "go.coverOnSingleTest": true,
  "go.coverOnSingleTestFile": true,
  "go.toolsManagement.autoUpdate": true
}
```

#### Recommended VS Code Extensions

```json
{
  "recommendations": [
    "golang.go",
    "eamodio.gitlens",
    "rangav.vscode-thunder-client"
  ]
}
```

### Other IDEs

- **GoLand**: JetBrains' dedicated Go IDE with excellent support
- **Vim/Neovim**: Use vim-go plugin
- **Emacs**: Use go-mode

## Running Tests

Run all tests:

```bash
make tests
```

Run tests with formatted output:

```bash
make testsum
```

Run a specific test:

```bash
make tests-TestUserModel
```

Or use the full test name:

```bash
go test -v ./... -run TestUserService_CreateUser
```

## Build and Run

### Quick Start

Run the application directly:

```bash
make start
```

This executes `go run main.go service`.

### Build Binary

Build the executable:

```bash
make build
```

The binary will be created at `./bin/go-fiber-template`.

### Run with Hot Reload

For development with automatic reloading:

```bash
air
```

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

Edit code and see changes live with Air:

```bash
air
```

### 3. Run Tests

```bash
make tests
```

### 4. Lint Code

```bash
make lint
```

### 5. Update Swagger Docs

If you modified handler annotations:

```bash
make swagger
```

### 6. Commit Changes

```bash
git add .
git commit -m "feat: add your feature"
```

### 7. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

## Common Issues

### Database Connection Failed

**Problem:** `connection refused` or `database does not exist`

**Solution:**
1. Verify PostgreSQL is running: `pgrep postgres`
2. Check credentials in `.env`
3. Ensure database exists: `psql -U postgres -l`
4. Verify `DATABASE_HOST=localhost` (not `postgresdb`) for local development

### Migration Errors

**Problem:** `Dirty database` or migration version conflicts

**Solution:**
```bash
# Force migration to specific version
make migrate-down

# Then re-run
make migrate-up
```

### Port Already in Use

**Problem:** `bind: address already in use`

**Solution:**
1. Change `APP_PORT` in `.env`
2. Or kill the process using port 8888:
```bash
# Linux/macOS
lsof -ti:8888 | xargs kill -9

# Or find and kill manually
lsof -i:8888
```

### Go Module Errors

**Problem:** Module checksum mismatches or missing dependencies

**Solution:**
```bash
go mod tidy
go mod download
```

### Air Not Reloading

**Problem:** Changes not detected

**Solution:**
1. Check `.air.toml` includes your file extensions
2. Ensure files are not in `exclude_dir`
3. Verify Air is watching the correct directory

## Docker Development

For containerized development, use Docker Compose:

**Start all services:**

```bash
make docker
```

This starts the application, PostgreSQL, and Adminer (database UI).

**Stop and clean up:**

```bash
make docker-down
```

**Run migrations in Docker:**

```bash
make migrate-docker-up
```

Access Adminer at `http://localhost:8080` to manage the database.

## See Also

- [Architecture Overview](Architecture-Overview.md) - Understand the codebase structure
- [Testing Guide](Testing-Guide.md) - Learn about testing conventions
- [Coding Standards](Coding-Standards.md) - Code style and conventions
- [Contributing Guidelines](../users/Contributing-Guide.md) - How to contribute
