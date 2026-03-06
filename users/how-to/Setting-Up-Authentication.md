# Setting Up Authentication

> [!TIP]
> **Level:** 🟡 Intermediate | **Time:** 15 minutes

Learn to configure JWT and OAuth2 authentication in your application.

## Overview

The template supports two authentication methods:

1. **JWT (JSON Web Tokens)** - Standard token-based auth
2. **OAuth2 (Google)** - Third-party authentication

## JWT Authentication

### Configuration

Configure JWT in `config.yaml`:

```yaml
jwt:
  secret: "your-secret-key-min-32-chars"
  expire: "30m"          # Access token lifetime
  refresh_expire: 7      # Refresh token lifetime (in days)
  issuer: "your-app-name"
```

> [!WARNING]
> Use a strong, random secret in production. Generate with:
> ```bash
> openssl rand -base64 32
> ```

### Protecting Routes

Use the `JWTAuth` middleware to protect routes:

```go
import "app/internal/pkg/middleware"

// Require authentication only
user.Get("/profile", r.AuthMiddleware.JWTAuth(), r.UserHandler.GetProfile)

// Require authentication + specific permission
user.Delete("/:userId", r.AuthMiddleware.JWTAuth("manageUsers"), r.UserHandler.DeleteUser)
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Auth

    Client->>API: POST /auth/register
    API->>Auth: Create user
    Auth->>Client: Return access + refresh token

    Client->>API: GET /v1/users (with token)
    API->>Auth: Validate JWT
    Auth->>Client: Return data

    Client->>API: POST /auth/refresh-tokens
    API->>Auth: Validate refresh token
    Auth->>Client: Return new access token
```

### Token Endpoints

> [!NOTE]
> Auth routes are at the root level (`/auth/*`), not under `/v1`.

**Register:** `POST /auth/register`
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Login:** `POST /auth/login`
```json
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Refresh Tokens:** `POST /auth/refresh-tokens`
```json
{
  "refreshToken": "your-refresh-token"
}
```

### Using Authenticated Requests

Include the JWT in the Authorization header:

```bash
curl https://api.example.com/v1/users \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## Role-Based Authorization

### Define Permissions

Edit `config/roles.go`:

```go
var allRoles = map[string][]string{
    "user":  {"viewProfile"},
    "admin": {"viewProfile", "manageUsers", "manageProducts"},
}
```

### Assign Permissions to Routes

```go
// Only users with "manageUsers" permission
user.Post("/", r.AuthMiddleware.JWTAuth("manageUsers"), r.UserHandler.CreateUser)

// Multiple permissions (user needs at least one)
user.Delete("/", r.AuthMiddleware.JWTAuth("manageUsers", "deleteUsers"), r.UserHandler.DeleteUser)
```

### User Roles in Database

Users have a `role` field. Set it when creating users:

```go
user := &domain.User{
    Name:  "Admin User",
    Email: "admin@example.com",
    Role:  "admin",  // or "user"
}
```

## OAuth2 (Google)

### Prerequisites

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URI

### Configuration

Add to `config.yaml`:

```yaml
oauth2:
  google_client_id: "your-client-id.apps.googleusercontent.com"
  google_client_secret: "your-client-secret"
  redirect_url: "http://localhost:8888/auth/google-callback"
```

Or use `.env`:

```bash
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
REDIRECT_URL=http://localhost:8888/auth/google-callback
```

### OAuth Flow

```mermaid
graph LR
    A[User] --> B[Click Login with Google]
    B --> C[Redirect to Google]
    C --> D[User approves]
    D --> E[Redirect to callback]
    E --> F[Exchange code for token]
    F --> G[Get user info]
    G --> H[Create/find user]
    H --> I[Return JWT tokens]
```

### OAuth Endpoints

> [!NOTE]
> Auth routes are at the root level (`/auth/*`), not under `/v1`.

**Initiate:** `GET /auth/google`

**Callback:** `GET /auth/google-callback?code=...`

### Testing OAuth Locally

1. Use ngrok or similar for local testing:
   ```bash
   ngrok http 8888
   ```

2. Update redirect URL in Google Console with ngrok URL

3. Test the flow

## Token Storage Best Practices

### Frontend Storage

| Method | Secure | Notes |
|--------|--------|-------|
| HttpOnly Cookies | ✅ Best | Protected from XSS |
| Memory | ✅ Good | Lost on refresh |
| LocalStorage | ❌ Risk | Vulnerable to XSS |

Recommended: Use HttpOnly cookies with SameSite=Strict

### Backend Storage

Store refresh tokens securely in database:
- Hash them before storing
- Associate with user
- Implement token rotation
- Set expiration

## Security Best Practices

1. **Always use HTTPS in production**
2. **Set short token expiration** (15-30 min for access tokens)
3. **Implement token rotation** for refresh tokens
4. **Validate token signature** on every request
5. **Use strong secret keys** (min 32 characters)
6. **Implement rate limiting** on auth endpoints
7. **Log authentication events** for audit
8. **Revoke tokens** on password change/logout

## Common Issues

### Token Expired

```json
{
  "status": "error",
  "message": "token expired"
}
```

Solution: Use refresh token endpoint

### Invalid Signature

```json
{
  "status": "error",
  "message": "signature is invalid"
}
```

Solution: Check JWT_SECRET matches between services

### Missing Authorization Header

```json
{
  "status": "error",
  "message": "Missing authorization header"
}
```

Solution: Add `Authorization: Bearer <token>` header

## See Also

- [Configuration Guide](../Configuration-Guide) - Full config reference
- [OAuth2 Integration](OAuth2-Integration) - Detailed OAuth setup
- [Error Codes](../reference/Error-Codes) - Authentication error reference
