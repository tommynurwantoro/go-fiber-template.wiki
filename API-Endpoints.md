# API Endpoints Reference

This page provides a comprehensive reference for all API endpoints in the go-fiber-template application.

## Base URL

```
http://localhost:8888
```

## Authentication

Most endpoints require JWT authentication. Include the access token in the Authorization header:

```
Authorization: Bearer <access_token>
```

## Response Format

All responses follow a consistent format:

### Success Response
```json
{
  "status": "success",
  "message": "Operation completed successfully",
  "data": { ... },
  "metadata": {
    "page": 1,
    "limit": 10,
    "total_pages": 1,
    "total_results": 1
  }
}
```

### Error Response
```json
{
  "status": "error",
  "message": "Error description",
  "traceId": "uuid"
}
```

---

## Health Endpoints

### GET /health-check

Check the health status of all services (PostgreSQL, Memory).

**Authentication:** None required

**Query Parameters:** None

**Success Response (200):**
```json
{
  "status": "success",
  "code": 200,
  "message": "All services healthy",
  "is_healthy": true,
  "result": [
    {
      "status": "success",
      "name": "Postgre",
      "message": "Postgre is up and running",
      "is_up": true
    }
  ]
}
```

**Error Response (500):**
```json
{
  "status": "error",
  "code": 500,
  "message": "Health check completed",
  "is_healthy": false,
  "result": [ ... ]
}
```

---

## Authentication Endpoints

### POST /auth/register

Create a new user account and receive authentication tokens.

**Authentication:** None required

**Request Body:**
```json
{
  "name": "fake name",
  "email": "fake@example.com",
  "password": "password1"
}
```

**Field Validation:**
- `name`: Required, max 50 characters
- `email`: Required, max 50 characters, must be valid email format
- `password`: Required, 8-20 characters, must meet strong password requirements

**Success Response (201):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "fake name",
  "email": "fake@example.com",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "access_token_expires_at": "2024-10-07T11:56:46.618180553Z",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token_expires_at": "2024-10-07T11:56:46.618180553Z"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `409` - Email already taken

---

### POST /auth/login

Authenticate with email and password to receive access and refresh tokens.

**Authentication:** None required

**Request Body:**
```json
{
  "email": "fake@example.com",
  "password": "password1"
}
```

**Field Validation:**
- `email`: Required, max 50 characters
- `password`: Required, 8-20 characters

**Success Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "access_token_expires_at": "2024-10-07T11:56:46.618180553Z",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token_expires_at": "2024-10-07T11:56:46.618180553Z"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid email or password
- `404` - User not found

---

### POST /auth/logout

Invalidate a refresh token to log out the user.

**Authentication:** None required (refresh token in request body)

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Field Validation:**
- `refresh_token`: Required, max 255 characters

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid or expired refresh token
- `404` - Token not found

---

### POST /auth/refresh-tokens

Exchange a valid refresh token for a new access token.

**Authentication:** None required (refresh token in request body)

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Field Validation:**
- `refresh_token`: Required, max 255 characters

**Success Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_at": "2024-10-07T11:56:46.618180553Z"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid or expired refresh token
- `404` - Token not found

---

### POST /auth/forgot-password

Initiate password reset by sending a reset email. Requires email and current password for verification.

**Authentication:** None required

**Request Body:**
```json
{
  "email": "fake@example.com",
  "password": "password1"
}
```

**Field Validation:**
- `email`: Required, max 50 characters
- `password`: Required, 8-20 characters

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid email or password
- `404` - User not found

---

### POST /auth/reset-password

Reset password using the token received from the forgot-password email.

**Authentication:** None required

**Request Body:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "password": "newPassword1"
}
```

**Field Validation:**
- `token`: Required, max 255 characters
- `password`: Required, 8-20 characters

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid or expired reset token
- `404` - User not found

---

### POST /auth/send-verification-email

Send a verification email to the authenticated user.

**Authentication:** Required (Bearer token)

**Request Body:** None

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully"
}
```

**Error Responses:**
- `401` - Invalid or missing access token

---

### POST /auth/verify-email

Verify email address using the token from the verification email.

**Authentication:** None required

**Request Body:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Field Validation:**
- `token`: Required, max 255 characters

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully"
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid or expired verification token
- `404` - User not found

---

### GET /auth/google

Initiate Google OAuth2 login flow. Redirects to Google consent page.

**Authentication:** None required

**Usage:** Open this URL in a browser

**Response (303):** Redirects to Google OAuth consent page

---

### GET /auth/google-callback

OAuth2 callback endpoint. Exchanges authorization code for tokens and creates/updates user.

**Authentication:** None required

**Query Parameters:**
- `code` (required): Authorization code from Google
- `state` (required): State parameter for CSRF protection

**Success Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "access_token_expires_at": "2024-10-07T11:56:46.618180553Z",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token_expires_at": "2024-10-07T11:56:46.618180553Z"
}
```

**Error Responses:**
- `401` - Invalid state or authorization code

---

## User Management Endpoints

### GET /v1/users

Retrieve a paginated list of users. Admin access required (getUsers permission).

**Authentication:** Required (Bearer token with `getUsers` permission)

**Query Parameters:**
- `page` (optional, default: 1): Page number
- `limit` (optional, default: 10): Items per page
- `search` (optional): Search by name, email, or role

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully",
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "fake name",
      "email": "fake@example.com",
      "role": "user",
      "is_email_verified": false
    }
  ],
  "metadata": {
    "page": 1,
    "limit": 10,
    "total_pages": 1,
    "total_results": 1
  }
}
```

**Error Responses:**
- `400` - Invalid query parameters
- `401` - Invalid or missing access token
- `403` - Insufficient permissions

---

### POST /v1/users

Create a new user. Admin access required (manageUsers permission).

**Authentication:** Required (Bearer token with `manageUsers` permission)

**Request Body:**
```json
{
  "name": "fake name",
  "email": "fake@example.com",
  "password": "password1",
  "role": "user"
}
```

**Field Validation:**
- `name`: Required, max 50 characters
- `email`: Required, max 50 characters
- `password`: Required, 8-20 characters
- `role`: Required, must be "user" or "admin"

**Success Response (201):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "fake name",
  "email": "fake@example.com",
  "role": "user",
  "is_email_verified": false
}
```

**Error Responses:**
- `400` - Invalid request body or validation failed
- `401` - Invalid or missing access token
- `403` - Insufficient permissions
- `409` - Email already in use

---

### GET /v1/users/:userId

Fetch a user by ID. Users can fetch their own data; admins (getUsers permission) can fetch any user.

**Authentication:** Required (Bearer token)

**Path Parameters:**
- `userId` (required): User UUID

**Success Response (200):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "fake name",
  "email": "fake@example.com",
  "role": "user",
  "is_email_verified": false
}
```

**Error Responses:**
- `400` - Invalid user ID format
- `401` - Invalid or missing access token
- `403` - Insufficient permissions
- `404` - User not found

---

### PATCH /v1/users/:userId

Update a user by ID. Users can update their own data; admins (manageUsers permission) can update any user.

**Authentication:** Required (Bearer token)

**Path Parameters:**
- `userId` (required): User UUID

**Request Body:**
```json
{
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "updated name",
  "email": "updated@example.com",
  "password": "newPassword1"
}
```

**Field Validation:**
- `user_id`: Required (UUID)
- `name`: Optional, max 50 characters
- `email`: Optional, max 50 characters
- `password`: Optional, 8-20 characters

**Note:** At least one of `name`, `email`, or `password` must be provided.

**Success Response (200):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "updated name",
  "email": "updated@example.com",
  "role": "user",
  "is_email_verified": false
}
```

**Error Responses:**
- `400` - Invalid user ID or request body
- `401` - Invalid or missing access token
- `403` - Insufficient permissions
- `404` - User not found
- `409` - Email already in use

---

### DELETE /v1/users/:userId

Delete a user by ID. Users can delete themselves; admins (manageUsers permission) can delete any user. All associated tokens are revoked.

**Authentication:** Required (Bearer token)

**Path Parameters:**
- `userId` (required): User UUID

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Operation completed successfully"
}
```

**Error Responses:**
- `400` - Invalid user ID format
- `401` - Invalid or missing access token
- `403` - Insufficient permissions
- `404` - User not found

---

## Documentation Endpoint

### GET /v1/docs/* (Development only)

Access Swagger UI documentation. Only available in development environment.

**Authentication:** None required

**Availability:** Development environment only

---

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200  | OK - Request successful |
| 201  | Created - Resource created successfully |
| 303  | See Other - Redirect (OAuth flow) |
| 400  | Bad Request - Invalid request body or validation failed |
| 401  | Unauthorized - Authentication required or failed |
| 403  | Forbidden - Insufficient permissions |
| 404  | Not Found - Resource not found |
| 409  | Conflict - Resource already exists (e.g., duplicate email) |
| 500  | Internal Server Error - Server error |

---

## Rate Limiting

Currently, there are no rate limits implemented on endpoints. Consider implementing rate limiting for production use.

---

## Versioning

Current API version: v1

The API uses URL path versioning (`/v1/...`). Future versions will be released as `/v2/`, etc.

---

## Interactive Documentation

When running in development mode, interactive Swagger UI documentation is available at:

```
http://localhost:8888/v1/docs/
```

This allows you to test all endpoints directly from your browser.
