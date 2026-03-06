# Configuration Guide

> [!TIP]
> **Level:** 🟢 Beginner | **Time:** 15 minutes

Learn how to configure the Go Fiber Template for your needs.

## Configuration Overview

The template uses a **two-tier configuration system**:

1. **`config.yaml`** - Primary configuration file (version controlled)
2. **`.env`** - Environment-specific overrides (not version controlled)

This approach allows you to:
- Keep default settings in `config.yaml`
- Override sensitive values via `.env`
- Support multiple environments (dev, staging, prod)

## config.yaml Structure

The main configuration file is organized into sections:

### App Configuration

```yaml
app_name: "my-app"          # Application name
app_version: "1.0.0"        # Application version
environment: "development"   # Environment: development | production
```

### HTTP Server

```yaml
http:
  host: "0.0.0.0"      # Bind address (0.0.0.0 = all interfaces)
  port: 8888           # Server port
  write_timeout: 30s   # HTTP write timeout
  read_timeout: 30s    # HTTP read timeout
```

### Database

```yaml
database:
  host: "localhost"
  port: 5432
  name: "fiberdb"
  user: "postgres"
  password: "changemeinproduction"
  ssl_mode: "disable"
  max_idle_conn: 10           # Maximum idle connections
  conn_max_lifetime: 10m      # Connection max lifetime
  max_open_conn: 100          # Maximum open connections
```

### JWT (Authentication)

```yaml
jwt:
  secret: "changemeinproduction"        # JWT signing secret
  expire: 30m                           # Access token lifetime
  refresh_expire: 7                    # Refresh token lifetime (in days)
  reset_password_expire: 10m           # Reset password token lifetime
  verify_email_expire: 10m             # Verify email token lifetime
```

### SMTP (Email)

```yaml
smtp:
  host: "smtp.gmail.com"
  port: 587
  username: "your-email@gmail.com"
  password: "your-app-password"
  from: "noreply@yourapp.com"
```

### OAuth2 (Google)

```yaml
oauth2:
  google_client_id: "your-client-id.apps.googleusercontent.com"
  google_client_secret: "your-client-secret"
  redirect_url: "http://localhost:8888/auth/google-callback"
```

### Logging

```yaml
log:
  file_location: "logs"      # Directory for log files
  file_max_size: 50          # Max file size in MB
  file_max_backup: 10        # Max number of backup files
  file_max_age: 7            # Max age of log files in days
  stdout: true               # Enable stdout logging
```

## Environment Variables (.env)

Use `.env` to override `config.yaml` values. This file is **not** tracked in git.

### Creating .env

```bash
cp .env.example .env
```

### Common Overrides

```bash
# Server
APP_PORT=3000
ENVIRONMENT=production

# Database (for production)
DATABASE_HOST=production-db.example.com
DATABASE_PASSWORD=secure-password

# JWT (must be unique per deployment)
JWT_SECRET=unique-random-secret-string

# SMTP (actual credentials)
SMTP_HOST=smtp.example.com
SMTP_USERNAME=production@example.com
SMTP_PASSWORD=actual-password
SMTP_FROM=noreply@example.com

# OAuth2 (Google)
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
REDIRECT_URL=https://yourapp.com/auth/google-callback
```

## Configuration Priority

Values are loaded in this order (later overrides earlier):

1. `config.yaml` defaults
2. `.env` file overrides
3. Environment variables (if set)

Example: If `APP_PORT` is set in the shell environment, it takes precedence over `.env` and `config.yaml`.

## Environment-Specific Configs

### Development

```yaml
environment: "development"
log:
  stdout: true
```

### Production

```yaml
environment: "production"
log:
  stdout: false
  file_location: "logs"
database:
  ssl_mode: "require"
```

## Best Practices

1. **Never commit secrets** - Use `.env` for sensitive data
2. **Document all config options** - Add comments in `config.yaml`
3. **Use strong secrets** - Generate random JWT secrets for production
4. **Validate on startup** - The app validates required settings
5. **Keep .env.example updated** - Add new config options to the example

## Testing Your Configuration

### Verify Configuration Loads

```bash
make start
# Check logs for configuration output
```

### Test Database Connection

```bash
make migrate-up
# Should successfully connect and run migrations
```

## Common Issues

### Port Already in Use

```bash
# Error: bind: address already in use
# Solution: Change port in .env
APP_PORT=3000
```

### Database Connection Failed

```bash
# Verify PostgreSQL is running
pg_isready -h localhost -p 5432

# Check credentials
psql -h localhost -U postgres -d fiberdb
```

### JWT Secret Too Short

```bash
# Use at least 32 characters
JWT_SECRET=$(openssl rand -base64 32)
```

## See Also

- [Quick Start](Quick-Start) - Initial setup guide
- [Email Configuration](how-to/Email-Configuration) - SMTP setup details
- [OAuth2 Integration](how-to/OAuth2-Integration) - Google OAuth setup
- [Configuration Options](../reference/Configuration-Options) - Full reference
