# Troubleshooting

> [!TIP]
> **Level:** 🟢 Beginner | **Time:** 🎯 5 minutes to find solution

Encountering issues? This guide helps you diagnose and resolve common problems with the Go Fiber Template.

## Overview

This troubleshooting guide covers the most common issues users encounter when setting up, running, and deploying applications built with the Go Fiber Template. Issues are organized by category with clear symptoms and step-by-step solutions.

## Quick Diagnosis

Use this flowchart to quickly identify your issue:

```mermaid
graph TD
    A[App not working?] --> B{What's the symptom?}
    B -->|Won't start| C[Build/Run Issues]
    B -->|Can't connect to DB| D[Database Issues]
    B -->|Auth/JWT errors| E[Authentication Issues]
    B -->|Emails not sending| F[Email/SMTP Issues]
    B -->|Docker problems| G[Docker Issues]
    B -->|Install/setup failed| H[Installation Issues]

    C --> C1[Check Go version<br/>Check dependencies<br/>Verify config.yaml]
    D --> D1[Check PostgreSQL running<br/>Verify credentials<br/>Run migrations]
    E --> E1[Verify JWT secret<br/>Check token expiration<br/>Validate middleware]
    F --> F1[Check SMTP settings<br/>Test credentials<br/>Verify ports]
    G --> G1[Check Docker daemon<br/>Verify network<br/>Review logs]
    H --> H1[Check Go version<br/>Verify module path<br/>Clean cache]
```

## Installation & Setup Issues

### Issue: "go: cannot find main module"

**Symptom:**
```
go: cannot find main module
```

**Solutions:**
1. **Initialize Go module** (if not done):
   ```bash
   go mod init your-module-path
   ```

2. **Verify go.mod exists** in project root:
   ```bash
   ls -la go.mod
   ```

3. **Check you're in the correct directory**:
   ```bash
   pwd  # Should be project root
   ```

### Issue: "go: module name is invalid"

**Symptom:**
```
go: module name is invalid
```

**Solutions:**
1. **Update go.mod** with correct module path:
   ```bash
   # Edit go.mod and change module name
   module github.com/yourusername/your-project
   ```

2. **Run go mod tidy**:
   ```bash
   go mod tidy
   ```

### Issue: Dependencies won't install

**Symptom:**
```
go: github.com/...: unrecognized import path
```

**Solutions:**
1. **Check Go version** (requires Go 1.26):
   ```bash
   go version
   ```

2. **Clean module cache**:
   ```bash
   go clean -modcache
   go mod tidy
   ```

3. **Set Go proxy** (if in restricted region):
   ```bash
   export GOPROXY=https://goproxy.cn,direct
   go mod tidy
   ```

### Issue: Module path mismatch after renaming

**Symptom:** Build fails after renaming module from template

**Solutions:**
1. **Update all import paths**:
   ```bash
   # Find all files with old module path
   grep -r "github.com/tommynurwantoro/go-fiber-template" --include="*.go" .

   # Replace with your module path
   find . -name "*.go" -type f -exec sed -i 's|github.com/tommynurwantoro/go-fiber-template|github.com/yourusername/your-project|g' {} +
   ```

2. **Update go.mod**:
   ```bash
   # Edit go.mod
   module github.com/yourusername/your-project
   ```

3. **Rebuild**:
   ```bash
   go mod tidy
   make build
   ```

## Database Issues

### Issue: "connection refused" or "can't connect to database"

**Symptom:**
```
error: connection refused
connection error: failed to connect to database
```

**Solutions:**
1. **Verify PostgreSQL is running**:
   ```bash
   # Local PostgreSQL
   psql -U postgres -h localhost

   # Docker
   docker ps | grep postgres
   ```

2. **Check connection settings in config.yaml**:
   ```yaml
   database:
     host: "localhost"      # or "postgres" in Docker
     port: 5432
     name: "your_database"
     user: "postgres"
     password: "your_password"
   ```

3. **Test connectivity**:
   ```bash
   # Local
   psql -h localhost -U postgres -d your_database

   # Docker
   docker exec -it postgres-container psql -U postgres -d your_database
   ```

4. **Verify .env file**:
   ```bash
   cat .env | grep DATABASE
   ```

### Issue: "database does not exist"

**Symptom:**
```
error: database "your_database" does not exist
```

**Solutions:**
1. **Create the database**:
   ```bash
   # Local
   psql -U postgres -c "CREATE DATABASE your_database;"

   # Docker
   docker exec -it postgres-container psql -U postgres -c "CREATE DATABASE your_database;"
   ```

2. **Verify database exists**:
   ```bash
   psql -U postgres -l | grep your_database
   ```

### Issue: Migrations fail with "Dirty database state"

**Symptom:**
```
Dirty database version 20240929085103. Fix and force version
```

**Solutions:**
1. **Identify the failed migration**:
   ```bash
   # Check migration status
   psql -U postgres -d your_database -c "SELECT * FROM schema_migrations;"
   ```

2. **Fix the migration file** and force version:
   ```bash
   # Force to previous version (recommended)
   make migrate-down

   # Or force specific version (manual fallback)
   migrate -database "postgres://user:pass@localhost:5432/dbname?sslmode=disable" \
     -path internal/adapter/database/migrations force <version>
   ```

3. **Re-run migrations**:
   ```bash
   make migrate-up
   ```

### Issue: "relation does not exist"

**Symptom:**
```
ERROR: relation "users" does not exist
```

**Solutions:**
1. **Run migrations**:
   ```bash
   # Local
   make migrate-up

   # Docker
   make migrate-docker-up
   ```

2. **Verify tables exist**:
   ```bash
   psql -U postgres -d your_database -c "\dt"
   ```

3. **Check migration files exist**:
   ```bash
   ls -la internal/adapter/database/migrations/
   ```

### Issue: Foreign key constraint fails

**Symptom:**
```
ERROR: insert or update on table violates foreign key constraint
```

**Solutions:**
1. **Verify referenced record exists**:
   ```bash
   psql -U postgres -d your_database -c "SELECT * FROM users WHERE id = 'user-id';"
   ```

2. **Check foreign key definition** in migration:
   ```sql
   CONSTRAINT fk_user
     FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
   ```

3. **Ensure correct order of operations** (create parent before child)

### Issue: Docker database connection fails

**Symptom:** App can't connect to PostgreSQL in Docker

**Solutions:**
1. **Verify Docker network**:
   ```bash
   docker network ls | grep go-fiber-template
   ```

2. **Use correct hostname in config.yaml**:
   ```yaml
   database:
     host: "postgres"  # NOT localhost in Docker
   ```

3. **Ensure both containers are on same network**:
   ```bash
   docker network inspect go-fiber-template_go-network
   ```

4. **Check container is running**:
   ```bash
   docker ps | grep postgres
   ```

## Authentication & JWT Issues

### Issue: "invalid token" or "token not found"

**Symptom:**
```
{
  "message": "invalid token"
}
```

**Solutions:**
1. **Check JWT configuration in config.yaml**:
   ```yaml
   jwt:
     secret: "your-secret-key-change-this"
     expire: 30m
     refresh_expire: 168h
   ```

2. **Verify token format** (should be `Bearer <token>`):
   ```bash
   curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:8888/v1/users/me
   ```

3. **Check token expiration**:
   - Decode JWT at [jwt.io](https://jwt.io)
   - Verify `exp` claim is in the future

4. **Regenerate tokens**:
   ```bash
   # Login again to get fresh tokens
   curl -X POST http://localhost:8888/v1/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"user@example.com","password":"password123!"}'
   ```

### Issue: "user not found" after registration

**Symptom:**
```
{
  "error": "user not found"
}
```

**Solutions:**
1. **Check if user exists in database**:
   ```bash
   psql -U postgres -d your_database -c "SELECT * FROM users WHERE email = 'user@example.com';"
   ```

2. **Verify registration succeeded**:
   ```bash
   curl -X POST http://localhost:8888/v1/auth/register \
     -H "Content-Type: application/json" \
     -d '{"name":"Test User","email":"test@example.com","password":"SecurePass123!"}'
   ```

3. **Check for validation errors** in response

### Issue: "invalid email or password"

**Symptom:**
```
{
  "message": "invalid email or password"
}
```

**Solutions:**
1. **Verify credentials are correct**

2. **Check user exists**:
   ```bash
   psql -U postgres -d your_database -c "SELECT email, verified_email FROM users WHERE email = 'user@example.com';"
   ```

3. **Reset password** if forgotten:
   ```bash
   curl -X POST http://localhost:8888/v1/auth/forgot-password \
     -H "Content-Type: application/json" \
     -d '{"email":"user@example.com"}'
   ```

4. **Check password hashing** in logs for errors

### Issue: Middleware blocks all requests

**Symptom:** All authenticated endpoints return 401

**Solutions:**
1. **Verify middleware is configured correctly**:
   ```go
   user.Get("/", r.AuthMiddleware.JWTAuth("getUsers"), r.UserHandler.GetUsers)
   ```

2. **Check permission exists in config/roles.go**:
   ```go
   var allRoles = map[string][]string{
     "user":  {},
     "admin": {"getUsers", "manageUsers"},
   }
   ```

3. **Verify user has correct role**:
   ```bash
   psql -U postgres -d your_database -c "SELECT id, email, role FROM users WHERE email = 'user@example.com';"
   ```

4. **Test without auth** to verify endpoint works:
   ```go
   // Temporarily remove middleware for testing
   user.Get("/", r.UserHandler.GetUsers)
   ```

## Email & SMTP Issues

### Issue: "535 Authentication failed"

**Symptom:**
```
535 Authentication failed
authentication error
```

**Solutions:**
1. **For Gmail**: Generate App Password
   - Go to [Google Account Settings](https://myaccount.google.com/security)
   - Enable 2-Step Verification
   - Generate App Password at [App Passwords](https://myaccount.google.com/apppasswords)
   - Use App Password (not account password)

2. **For SendGrid**: Verify API key
   ```yaml
   smtp:
     username: "apikey"  # Literal string
     password: "SG.your-api-key"
   ```

3. **Test credentials manually**:
   ```bash
   telnet smtp.gmail.com 587
   ```

### Issue: "connection refused" for SMTP

**Symptom:**
```
connection refused
dial tcp: lookup smtp.example.com: no such host
```

**Solutions:**
1. **Verify SMTP host and port in config.yaml**:
   ```yaml
   smtp:
     host: "smtp.gmail.com"  # Verify spelling
     port: 587               # 587 for TLS, 465 for SSL
   ```

2. **Check firewall settings**:
   ```bash
   # Test SMTP port
   telnet smtp.gmail.com 587
   ```

3. **Verify DNS resolution**:
   ```bash
   nslookup smtp.gmail.com
   ```

### Issue: Emails not received

**Symptom:** No error, but emails don't arrive

**Solutions:**
1. **Check spam/junk folders**

2. **Verify sender email** is authenticated:
   ```yaml
   smtp:
     from: "verified-email@example.com"
   ```

3. **Check email provider logs** (SendGrid dashboard, Gmail sent folder)

4. **Test with MailHog** for development:
   ```bash
   docker run -p 1025:1025 -p 8025:8025 mailhog/mailhog
   ```

   Configure:
   ```yaml
   smtp:
     host: "localhost"
     port: 1025
   ```

   View emails at http://localhost:8025

### Issue: "x509: certificate signed by unknown authority"

**Symptom:**
```
x509: certificate signed by unknown authority
```

**Solutions:**
1. **Ensure correct port** (587 for TLS, 465 for SSL):
   ```yaml
   smtp:
     port: 587  # TLS
   ```

2. **Check system certificates** are up to date

3. **Verify hostname matches certificate**

## Docker Issues

### Issue: "Cannot connect to Docker daemon"

**Symptom:**
```
Cannot connect to the Docker daemon at unix:///var/run/docker.sock
```

**Solutions:**
1. **Start Docker Desktop** or Docker service:
   ```bash
   # Linux
   sudo systemctl start docker

   # macOS/Windows
   # Start Docker Desktop application
   ```

2. **Verify Docker is running**:
   ```bash
   docker ps
   ```

3. **Check user permissions** (Linux):
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

### Issue: Container exits immediately

**Symptom:** Container starts then stops

**Solutions:**
1. **Check container logs**:
   ```bash
   docker logs <container-id>
   ```

2. **Verify configuration files** are mounted correctly:
   ```bash
   docker-compose config
   ```

3. **Check database connection** in Docker network

4. **Run in foreground** to see errors:
   ```bash
   docker-compose up
   ```

### Issue: "Port already allocated"

**Symptom:**
```
Error: bind: address already in use
```

**Solutions:**
1. **Find process using the port**:
   ```bash
   # macOS/Linux
   lsof -i :8888

   # Linux
   netstat -tulpn | grep 8888
   ```

2. **Kill the process** or change port in config.yaml

3. **Stop existing containers**:
   ```bash
   docker-compose down
   ```

## Build & Run Issues

### Issue: "command not found: make"

**Symptom:**
```
bash: make: command not found
```

**Solutions:**
1. **Install Make**:
   ```bash
   # macOS
   xcode-select --install

   # Ubuntu/Debian
   sudo apt-get install build-essential

   # CentOS/RHEL
   sudo yum groupinstall "Development Tools"
   ```

2. **Or run commands directly** without Makefile:
   ```bash
   # Instead of: make start
   go run cmd/main.go

   # Instead of: make build
   go build -o ./bin/go-fiber-template cmd/main.go
   ```

### Issue: Build fails with "undefined:"

**Symptom:**
```
undefined: SomeFunction
undefined: SomeType
```

**Solutions:**
1. **Run go mod tidy**:
   ```bash
   go mod tidy
   ```

2. **Check for typos** in function/variable names

3. **Verify all dependencies are installed**:
   ```bash
   go mod download
   ```

4. **Clean build cache**:
   ```bash
   go clean -cache
   go build ./...
   ```

### Issue: "address already in use"

**Symptom:**
```
Error: listen tcp :8888: bind: address already in use
```

**Solutions:**
1. **Kill existing process**:
   ```bash
   # Find process
   lsof -i :8888

   # Kill it
   kill -9 <PID>
   ```

2. **Change port** in config.yaml:
   ```yaml
   http:
     port: 8889
   ```

3. **Or use different port with environment variable**:
   ```bash
   HTTP_PORT=8889 make start
   ```

### Issue: Tests fail with "database is locked"

**Symptom:**
```
database is locked
database table is locked
```

**Solutions:**
1. **Close all database connections** between tests

2. **Use transaction rollback** in tests:
   ```go
   defer db.Rollback()
   ```

3. **Run tests sequentially**:
   ```bash
   go test -p=1 ./...
   ```

4. **Clean test database** (requires PostgreSQL client tools):
   ```bash
   dropdb testdb && createdb testdb
   make migrate-up
   ```

## Error Messages Reference

### Domain Errors

| Error | Meaning | Solution |
|-------|---------|----------|
| `user not found` | User doesn't exist in database | Verify email, check registration |
| `email already in use` | Duplicate email | Use different email or login |
| `invalid email or password` | Wrong credentials | Check password, reset if needed |
| `invalid token` | JWT token is invalid | Get new token via login |
| `token not found` | Token doesn't exist in database | Token expired or was deleted |
| `failed to generate token` | Token generation error | Check JWT secret in config |

### HTTP Status Codes

| Code | Meaning | Common Cause |
|------|---------|--------------|
| 400 | Bad Request | Invalid input, validation failed |
| 401 | Unauthorized | Missing or invalid token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource (email exists) |
| 500 | Internal Server Error | Server-side bug |
| 503 | Service Unavailable | Database or service down |

### Database Errors

| Error | Meaning | Solution |
|-------|---------|----------|
| `connection refused` | Can't reach database | Start PostgreSQL, check host/port |
| `database does not exist` | DB not created | Create database |
| `relation does not exist` | Table not created | Run migrations |
| `violates foreign key constraint` | Invalid reference | Create parent record first |
| `unique constraint violated` | Duplicate value | Use different value |

## Getting Help

If you can't resolve your issue:

1. **Search existing issues**:
   - [GitHub Issues](https://github.com/tommynurwantoro/go-fiber-template/issues)
   - Check if your problem has been reported

2. **Enable debug logging**:
   ```yaml
   environment: "development"
   ```

   Check logs for detailed error messages

3. **Provide diagnostic information** when asking for help:
   ```bash
   # System info
   go version
   psql --version
   docker --version

   # Configuration
   cat config.yaml | head -20

   # Database status
   psql -U postgres -l
   ```

4. **Create minimal reproducible example**:
   - Isolate the problem
   - Remove sensitive data
   - Share code snippets

5. **Ask in community**:
   - Open a GitHub Issue with details
   - Include error messages, logs, and steps to reproduce
   - Share your configuration (without secrets)

## Prevention Tips

### Best Practices

1. **Always run migrations** after schema changes:
   ```bash
   make migrate-up
   ```

2. **Test in development** before production:
   ```bash
   make tests
   ```

3. **Keep dependencies updated**:
   ```bash
   go get -u ./...
   go mod tidy
   ```

4. **Use environment variables** for sensitive data:
   ```bash
   cp .env.example .env
   # Edit .env with your secrets
   ```

5. **Monitor logs** for early warnings:
   ```bash
   make start 2>&1 | tee app.log
   ```

### Regular Maintenance

```bash
# Weekly checks
go mod tidy                          # Clean dependencies
make tests                           # Run tests
make lint                            # Check code quality
docker system prune -f              # Clean Docker resources

# Before deployment
make migrate-up                      # Apply migrations
make tests                           # Verify tests pass
make build                           # Test build
```

## See Also

- [Quick Start Guide](Quick-Start.md) - Initial setup and installation
- [Configuration Guide](Configuration-Guide.md) - Detailed configuration options
- [Database Migrations](how-to/Database-Migrations.md) - Managing schema changes
- [Setting Up Authentication](how-to/Setting-Up-Authentication.md) - JWT and OAuth2 setup
- [Email Configuration](how-to/Email-Configuration.md) - SMTP setup and testing
- [Adding New Features](how-to/Adding-New-Features.md) - Feature development guide

---

**Still stuck?** [Open an issue](https://github.com/tommynurwantoro/go-fiber-template/issues) with your error message, logs, and steps to reproduce.
