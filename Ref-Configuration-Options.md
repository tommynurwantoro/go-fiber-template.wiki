# Configuration Options Reference

This page provides a comprehensive reference for all configuration options in the go-fiber-template application.

## Configuration Files

The application uses a hierarchical configuration system:

1. **config.yaml** - Base configuration file (required)
2. **.env** - Environment-specific overrides (optional)
3. Environment variables - Runtime overrides (optional)

Configuration values are loaded in the following order (later values override earlier ones):
1. `config.yaml` defaults
2. `.env` file overrides
3. Environment variable overrides

---

## Configuration Structure

### Application Settings

#### app_name
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `APP_NAME`
- **Description:** Application name used in logging and headers
- **Example:** `go-fiber-template`

#### app_version
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `APP_VERSION`
- **Description:** Application version string
- **Example:** `v1.0.0`

#### environment
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `ENVIRONMENT`
- **Description:** Application environment mode
- **Valid Values:** `development`, `production`
- **Example:** `development`

**Note:** When `environment` is set to `development`, Swagger UI documentation is enabled at `/v1/docs/*`.

---

### HTTP Server Settings

#### http.host
- **Type:** `string`
- **Default:** `0.0.0.0`
- **Environment Variable:** `HTTP_HOST`
- **Description:** Server bind address
- **Example:** `0.0.0.0`

#### http.port
- **Type:** `integer`
- **Default:** `8888`
- **Environment Variable:** `HTTP_PORT`, `APP_PORT`
- **Description:** Server port number
- **Example:** `8888`

#### http.write_timeout
- **Type:** `duration`
- **Default:** `30s`
- **Environment Variable:** `HTTP_WRITE_TIMEOUT`
- **Description:** Maximum duration before timing out writes of responses
- **Format:** Go duration string (e.g., `30s`, `1m`, `1h`)
- **Example:** `30s`

#### http.read_timeout
- **Type:** `duration`
- **Default:** `30s`
- **Environment Variable:** `HTTP_READ_TIMEOUT`
- **Description:** Maximum duration before timing out reads of requests
- **Format:** Go duration string (e.g., `30s`, `1m`, `1h`)
- **Example:** `30s`

---

### Logging Settings

#### log.file_location
- **Type:** `string`
- **Default:** `logs`
- **Environment Variable:** `LOG_FILE_LOCATION`
- **Description:** Directory path for log files
- **Example:** `logs`

#### log.file_max_size
- **Type:** `integer`
- **Default:** `50`
- **Environment Variable:** `LOG_FILE_MAX_SIZE`
- **Description:** Maximum size in megabytes of a log file before rotation
- **Example:** `50`

#### log.file_max_backup
- **Type:** `integer`
- **Default:** `10`
- **Environment Variable:** `LOG_FILE_MAX_BACKUP`
- **Description:** Maximum number of old log files to retain
- **Example:** `10`

#### log.file_max_age
- **Type:** `integer`
- **Default:** `7`
- **Environment Variable:** `LOG_FILE_MAX_AGE`
- **Description:** Maximum number of days to retain old log files
- **Example:** `7`

#### log.stdout
- **Type:** `boolean`
- **Default:** `true`
- **Environment Variable:** `LOG_STDOUT`
- **Description:** Enable logging to standard output
- **Example:** `true`

---

### Database Settings

#### database.host
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `DATABASE_HOST`
- **Description:** PostgreSQL server hostname or IP address
- **Example:** `localhost`, `postgresdb`

#### database.port
- **Type:** `integer`
- **Default:** `5432`
- **Environment Variable:** `DATABASE_PORT`
- **Description:** PostgreSQL server port
- **Example:** `5432`

#### database.name
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `DATABASE_NAME`
- **Description:** Database name
- **Example:** `fiberdb`

#### database.user
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `DATABASE_USER`
- **Description:** Database user
- **Example:** `postgres`

#### database.password
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `DATABASE_PASSWORD`
- **Description:** Database password
- **Example:** `changemeinproduction`

#### database.ssl_mode
- **Type:** `string`
- **Default:** `disable`
- **Environment Variable:** `DATABASE_SSL_MODE`
- **Description:** PostgreSQL SSL mode
- **Valid Values:** `disable`, `require`, `verify-ca`, `verify-full`
- **Example:** `disable`

**Note:** For production, use `require` or higher for secure connections.

#### database.max_idle_conn
- **Type:** `integer`
- **Default:** `10`
- **Environment Variable:** `DATABASE_MAX_IDLE_CONN`
- **Description:** Maximum number of idle connections in the pool
- **Example:** `10`

#### database.conn_max_lifetime
- **Type:** `duration`
- **Default:** `10m`
- **Environment Variable:** `DATABASE_CONN_MAX_LIFETIME`
- **Description:** Maximum amount of time a connection may be reused
- **Format:** Go duration string (e.g., `10m`, `1h`)
- **Example:** `10m`

#### database.max_open_conn
- **Type:** `integer`
- **Default:** `100`
- **Environment Variable:** `DATABASE_MAX_OPEN_CONN`
- **Description:** Maximum number of open connections to the database
- **Example:** `100`

---

### JWT Settings

#### jwt.secret
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `JWT_SECRET`
- **Description:** Secret key for JWT token signing
- **Security:** Use a strong, random string in production
- **Example:** `changemeinproduction`

**Warning:** Never use the default secret in production. Generate a cryptographically secure random string.

#### jwt.expire
- **Type:** `duration`
- **Default:** `30m`
- **Environment Variable:** `JWT_EXPIRE`
- **Description:** Access token expiration time
- **Format:** Go duration string (e.g., `30m`, `1h`, `24h`)
- **Example:** `30m`

#### jwt.refresh_expire
- **Type:** `integer`
- **Default:** `7`
- **Environment Variable:** `JWT_REFRESH_EXPIRE`
- **Description:** Refresh token expiration time in days
- **Example:** `7`

#### jwt.reset_password_expire
- **Type:** `duration`
- **Default:** `10m`
- **Environment Variable:** `JWT_RESET_PASSWORD_EXPIRE`
- **Description:** Password reset token expiration time
- **Format:** Go duration string (e.g., `10m`, `30m`, `1h`)
- **Example:** `10m`

#### jwt.verify_email_expire
- **Type:** `duration`
- **Default:** `10m`
- **Environment Variable:** `JWT_VERIFY_EMAIL_EXPIRE`
- **Description:** Email verification token expiration time
- **Format:** Go duration string (e.g., `10m`, `30m`, `1h`)
- **Example:** `10m`

---

### SMTP Settings (Email)

#### smtp.host
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `SMTP_HOST`
- **Description:** SMTP server hostname
- **Example:** `smtp.gmail.com`, `email-server`

#### smtp.port
- **Type:** `integer`
- **Default:** `587`
- **Environment Variable:** `SMTP_PORT`
- **Description:** SMTP server port
- **Example:** `587`

**Note:** Port 587 is typically used for TLS (STARTTLS). Port 465 is used for SSL.

#### smtp.username
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `SMTP_USERNAME`
- **Description:** SMTP authentication username
- **Example:** `your-email@gmail.com`

#### smtp.password
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `SMTP_PASSWORD`
- **Description:** SMTP authentication password
- **Example:** `your-app-password`

**Note:** For Gmail, use an App Password rather than your account password.

#### smtp.from
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `SMTP_FROM`
- **Description:** From email address for outgoing emails
- **Example:** `noreply@yourapp.com`, `support@yourapp.com`

---

### OAuth2 Settings (Google)

#### oauth2.google_client_id
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `GOOGLE_CLIENT_ID`
- **Description:** Google OAuth2 client ID
- **Example:** `your-app-id.apps.googleusercontent.com`

**Setup:** Obtain from [Google Cloud Console](https://console.cloud.google.com/)

#### oauth2.google_client_secret
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `GOOGLE_CLIENT_SECRET`
- **Description:** Google OAuth2 client secret
- **Example:** `GOCSPX-random-string`

**Security:** Keep this value confidential and never commit it to version control.

#### oauth2.redirect_url
- **Type:** `string`
- **Default:** (empty)
- **Environment Variable:** `REDIRECT_URL`
- **Description:** OAuth2 callback URL
- **Example:** `http://localhost:8888/auth/google-callback`

**Note:** This URL must be registered in your Google OAuth2 application settings.

---

## Example Configuration Files

### config.yaml (Development)

```yaml
app_name: "go-fiber-template"
app_version: "v1.0.0"
environment: "development"

http:
  host: "0.0.0.0"
  port: 8888
  write_timeout: 30s
  read_timeout: 30s

log:
  file_location: "logs"
  file_max_size: 50
  file_max_backup: 10
  file_max_age: 7
  stdout: true

database:
  host: "localhost"
  port: 5432
  name: "fiberdb"
  user: "postgres"
  password: "postgres"
  ssl_mode: "disable"
  max_idle_conn: 10
  conn_max_lifetime: 10m
  max_open_conn: 100

jwt:
  secret: "development-secret-change-in-production"
  expire: 30m
  refresh_expire: 7
  reset_password_expire: 10m
  verify_email_expire: 10m

smtp:
  host: "localhost"
  port: 1025
  username: ""
  password: ""
  from: "noreply@localhost"

oauth2:
  google_client_id: ""
  google_client_secret: ""
  redirect_url: "http://localhost:8888/auth/google-callback"
```

### .env (Production Overrides)

```bash
# ONLY ADD VARIABLES TO OVERRIDE config.yaml DEFAULTS

# Server configuration
APP_NAME=myapp
APP_VERSION=v1.0.0
APP_PORT=8888

# Environment
ENVIRONMENT=production

# Database configuration
DATABASE_HOST=postgresdb
DATABASE_NAME=fiberdb
DATABASE_USER=postgres
DATABASE_PASSWORD=changemeinproduction

# JWT configuration
JWT_SECRET=changemeinproduction

# SMTP configuration
SMTP_HOST=email-server
SMTP_PORT=587
SMTP_USERNAME=changemeinproduction
SMTP_PASSWORD=changemeinproduction
SMTP_FROM=support@yourapp.com

# OAuth2 configuration
GOOGLE_CLIENT_ID=yourapps.googleusercontent.com
GOOGLE_CLIENT_SECRET=thisisasamplesecret
REDIRECT_URL=http://localhost:8888/auth/google-callback
```

---

## Configuration Best Practices

### Development Environment
1. Use `environment: development` to enable Swagger UI
2. Use local PostgreSQL instance or Docker container
3. Use a test SMTP server like [MailHog](https://github.com/mailhog/MailHog)
4. Keep sensitive values in `.env` (not committed to Git)

### Production Environment
1. Use `environment: production` to disable Swagger UI
2. Set strong, unique values for all secrets
3. Enable SSL for database connections (`ssl_mode: require`)
4. Use environment variables for all sensitive data
5. Never commit `.env` file to version control
6. Use a proper SMTP server for email delivery
7. Configure appropriate timeout values for your use case
8. Monitor log files and set up log rotation

### Security Checklist
- [ ] Change default passwords and secrets
- [ ] Enable SSL for database connections
- [ ] Use strong JWT secret (minimum 32 characters)
- [ ] Set appropriate token expiration times
- [ ] Configure OAuth2 redirect URLs properly
- [ ] Never commit `.env` file to version control
- [ ] Use environment variables for sensitive data
- [ ] Regularly rotate secrets and passwords

---

## Environment Variable Mapping

Environment variables are mapped to configuration keys using the following rules:

1. Dot notation is converted to underscores
2. All letters are uppercased
3. Nested keys use underscore separators

**Examples:**
- `jwt.secret` → `JWT_SECRET`
- `database.host` → `DATABASE_HOST`
- `http.read_timeout` → `HTTP_READ_TIMEOUT`

---

## Validation

Configuration is validated on application startup. The application will fail to start if:

- `config.yaml` file is missing or invalid
- Required database connection parameters are missing
- JWT secret is not configured (in production)

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - API authentication and endpoints
- [Error Codes](Error-Codes.md) - Configuration-related errors
- [Glossary](Glossary.md) - Terminology and concepts
