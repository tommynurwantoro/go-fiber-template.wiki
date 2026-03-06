# Quick Start Guide

> [!TIP]
> **Level:** 🟢 Beginner | **Time:** 10 minutes

Get up and running with the Go Fiber Template in minutes.

## Prerequisites

Before you begin, ensure you have:

- **Go 1.26+** - [Download Go](https://go.dev/dl/)
- **PostgreSQL** - Running locally or via Docker
- **Git** - For cloning the repository
- **Make** - For running commands (optional but recommended)

## Installation Methods

### Option 1: AI Agent Setup (Recommended)

Use any AI coding agent (Claude Code, Cursor, Copilot, Windsurf) with this prompt:

```
Clone https://github.com/tommynurwantoro/go-fiber-template.git and read setup.md to initialize the project
```

The agent will:
1. Ask for your Go module path
2. Ask for your app name
3. Ask for your database name
4. Rename the module and update configuration
5. Verify the build

### Option 2: Manual Installation

```bash
# Clone the repository
git clone --depth 1 https://github.com/tommynurwantoro/go-fiber-template.git
cd go-fiber-template

# Remove git history (optional)
rm -rf ./.git

# Initialize your own git repository
git init
git add .
git commit -m "Initial commit from go-fiber-template"

# Install dependencies
go mod tidy

# Copy environment file
cp .env.example .env
```

### Option 3: Docker Setup

```bash
# Clone and start with Docker
git clone https://github.com/tommynurwantoro/go-fiber-template.git
cd go-fiber-template
make docker
```

## Configuration

### Update config.yaml

Edit `config.yaml` with your settings:

```yaml
app_name: "my-app"
app_version: "1.0.0"
environment: "development"

database:
  host: "localhost"
  port: 5432
  name: "myapp_db"
  user: "postgres"
  password: "your-password"
```

### (Optional) Override with .env

Create `.env` file from `.env.example`:

```bash
cp .env.example .env
# Edit .env with your overrides
```

## Database Setup

### Run Migrations

```bash
# Local PostgreSQL
make migrate-up

# Or in Docker
make migrate-docker-up
```

This will create the necessary tables (`users`, `tokens`, etc.).

## Start the Application

### Development with Hot Reload

```bash
# Install Air first if you haven't
go install github.com/air-verse/air@latest

# Run with hot reload
air
```

### Standard Start

```bash
make start
```

### Docker Start

```bash
make docker
```

## Verify It's Working

1. **Check health endpoint:**
   ```bash
   curl http://localhost:8888/health-check
   ```

2. **View API docs:**
   Open http://localhost:8888/v1/docs in your browser

3. **Test registration:**
   ```bash
   curl -X POST http://localhost:8888/auth/register \
     -H "Content-Type: application/json" \
     -d '{"name":"Test User","email":"test@example.com","password":"SecurePass123!"}'
   ```

## Next Steps

- 📖 [Configuration Guide](Configuration-Guide) - Learn all configuration options
- 🔧 [Adding New Features](how-to/Adding-New-Features) - Build your first feature
- 🔐 [Setting Up Authentication](how-to/Setting-Up-Authentication) - Configure JWT/OAuth
- 🐛 [Troubleshooting](Troubleshooting) - Solve common issues

## See Also

- [Main README](../../README.md)
- [Project Architecture](../contributors/Architecture-Overview)
- [Contributing Guide](../../CONTRIBUTING.md)
