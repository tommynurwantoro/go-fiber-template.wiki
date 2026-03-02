# Getting Started

Get up and running with Go Fiber Template in 5 minutes.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Go 1.26+** - [Download Go](https://golang.org/dl/)
- **PostgreSQL 14+** - [Download PostgreSQL](https://www.postgresql.org/download/)
- **Docker** (optional) - [Download Docker](https://www.docker.com/get-started)
- **Air** (for live reload) - `go install github.com/air-verse/air@latest`
- **golangci-lint** - [Installation guide](https://golangci-lint.run/welcome/install)

### Verify Installation

```bash
go version    # Should be go1.26 or higher
psql --version # Should be 14 or higher
docker --version # If using Docker
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/tommynurwantoro/go-fiber-template.git
cd go-fiber-template
```

### Install Dependencies

```bash
go mod tidy
```

### Configure Environment

```bash
cp .env.example .env
# Edit .env with your configuration
```

**Key Environment Variables:**
- `DATABASE_HOST` - PostgreSQL host (default: `localhost`)
- `DATABASE_NAME` - Database name (default: `fiberdb`)
- `DATABASE_USER` - Database user (default: `postgres`)
- `DATABASE_PASSWORD` - Database password
- `JWT_SECRET` - Secret key for JWT tokens (change in production!)

## Quick Start (5 Minutes)

### 1. Start PostgreSQL

**Using Docker:**
```bash
docker-compose up -d postgresdb
```

**Or use local PostgreSQL:**
```bash
# Create database
createdb fiberdb
```

### 2. Run Migrations

```bash
# Local database
make migrate-up

# Or in Docker
make migrate-docker-up
```

### 3. Start the Server

```bash
# Regular start
make start

# Or with live reload
air
```

The server will start on `http://localhost:8888`

### 4. Verify Installation

Check the health endpoint:

```bash
curl http://localhost:8888/health-check
```

Expected response:
```json
{
  "status": "success",
  "message": "OK"
}
```

## Project Structure Overview

```
go-fiber-template/
├── cmd/                    # Application entrypoints (Cobra commands)
│   ├── cmd.go             # Root command
│   └── service.go         # Service command
├── config/                 # Configuration files
│   ├── model.go           # Configuration structs
│   ├── roles.go           # Role-based permissions
│   └── tokens.go          # Token configuration
├── internal/              # Private application code
│   ├── adapter/           # External adapters
│   │   ├── database/      # Database connection & migrations
│   │   ├── oauth/         # OAuth providers
│   │   ├── rest/          # Fiber app & error handling
│   │   └── email/         # Email adapter
│   ├── application/       # Application layer
│   │   ├── handler/       # HTTP handlers
│   │   ├── service/       # Business logic
│   │   ├── model/         # Request/response models
│   │   └── router/        # Route definitions
│   ├── bootstrap/         # App initialization & DI
│   ├── domain/            # Domain entities
│   └── pkg/               # Shared packages
│       ├── middleware/    # HTTP middleware
│       ├── validator/     # Request validation
│       ├── crypto/        # Hashing utilities
│       └── token/         # Token utilities
├── docs/                  # Swagger generated files
├── main.go                # Entry point
├── config.yaml            # Primary configuration
├── .env                   # Environment overrides
└── .env.example           # Environment template
```

## Running the Application

### Local Development

```bash
# Start server
make start

# Or with live reload (recommended for development)
air
```

### Using Docker

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Accessing API Documentation

Once the server is running, visit:

- **Swagger UI:** http://localhost:8888/v1/docs
- **Health Check:** http://localhost:8888/health-check

## Common Issues

### Port Already in Use

If port 8888 is already in use, change it in `.env`:

```bash
APP_PORT=8889
```

### Database Connection Failed

Ensure PostgreSQL is running:

```bash
# Using Docker
docker-compose ps postgresdb

# Using local PostgreSQL
pg_isready -h localhost -p 5432
```

### Migration Errors

If migrations fail, check:
1. Database exists: `psql -l | grep fiberdb`
2. Credentials in `.env` are correct
3. PostgreSQL is accepting connections

## Next Steps

- 📖 [Understand the Architecture](Architecture-Overview)
- 🎓 [Learn Core Concepts](Core-Concepts)
- 🛠️ [Follow How-to Guides](How-to-Guides)
