# Error Codes Reference

This page provides a comprehensive reference for all error codes, domain errors, and HTTP status codes used in the go-fiber-template application.

## Error Response Format

All errors follow a consistent response format:

```json
{
  "status": "error",
  "message": "Human-readable error description",
  "traceId": "uuid-for-tracking"
}
```

The `traceId` field can be used to correlate errors across service boundaries and in logs.

---

## HTTP Status Codes

### Success Codes

| Status Code | Name | Description |
|-------------|------|-------------|
| 200 | OK | Request completed successfully |
| 201 | Created | Resource created successfully |
| 303 | See Other | Redirect (used in OAuth flow) |

### Client Error Codes (4xx)

| Status Code | Name | Description |
|-------------|------|-------------|
| 400 | Bad Request | Invalid request body or validation failed |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Resource already exists (e.g., duplicate email) |

### Server Error Codes (5xx)

| Status Code | Name | Description |
|-------------|------|-------------|
| 500 | Internal Server Error | Unexpected server error |

---

## Domain Errors

Domain errors are defined in `internal/domain/myerrors/` and represent business logic errors that can occur during application execution.

### User Domain Errors

Defined in: `/internal/domain/myerrors/user.go`

| Error Constant | Message | HTTP Status | Description |
|----------------|---------|-------------|-------------|
| `ErrUserNotFound` | user not found | 404 | User with specified ID or email does not exist |
| `ErrEmailAlreadyInUse` | email already in use | 409 | Email address is already registered |
| `ErrGetUserFailed` | failed to get user | 500 | Database error when retrieving user |
| `ErrCreateUserFailed` | failed to create user | 500 | Database error when creating user |
| `ErrUpdateUserFailed` | failed to update user | 500 | Database error when updating user |
| `ErrDeleteUserFailed` | failed to delete user | 500 | Database error when deleting user |
| `ErrUpdatePassOrVerifyFailed` | failed to update user password or verifiedEmail | 500 | Database error when updating password or email verification |
| `ErrInvalidEmailOrPassword` | invalid email or password | 401 | Authentication credentials are incorrect |
| `ErrInvalidPassword` | invalid password | 400 | Password does not meet requirements |

### Token Domain Errors

Defined in: `/internal/domain/myerrors/token.go`

| Error Constant | Message | HTTP Status | Description |
|----------------|---------|-------------|-------------|
| `ErrDeleteTokenFailed` | failed to delete token | 500 | Database error when deleting token |
| `ErrDeleteAllTokenFailed` | failed to delete all token | 500 | Database error when deleting all tokens |
| `ErrSaveTokenFailed` | failed to save token | 500 | Database error when saving token |
| `ErrGetTokenByUserIDFailed` | failed to get token by user id | 500 | Database error when retrieving user tokens |
| `ErrTokenNotFound` | token not found | 404 | Token does not exist or is expired |
| `ErrGenerateTokenFailed` | failed to generate token | 500 | Error generating JWT token |
| `ErrInvalidToken` | invalid token | 401 | Token is malformed or invalid |
| `ErrInvalidTokenClaims` | invalid token claims | 401 | Token claims are invalid or corrupted |
| `ErrInvalidTokenType` | invalid token type | 401 | Token type is not recognized |
| `ErrInvalidTokenUserID` | invalid token user id | 401 | Token user ID is invalid |

### General Domain Errors

Defined in: `/internal/domain/myerrors/general.go`

| Error Constant | Message | HTTP Status | Description |
|----------------|---------|-------------|-------------|
| `ErrInvalidRequest` | invalid request | 400 | Request body or parameters are invalid |
| `ErrHashPassword` | error hashing password | 500 | Error while hashing password |

---

## Error Handling by Endpoint

### Authentication Endpoints

#### POST /auth/register

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing required fields, invalid email format, weak password |
| 409 | Email already taken | `ErrEmailAlreadyInUse` |

#### POST /auth/login

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing required fields, invalid email format |
| 401 | Invalid email or password | `ErrInvalidEmailOrPassword`, `ErrInvalidPassword` |
| 404 | User not found | `ErrUserNotFound` |

#### POST /auth/logout

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing or invalid refresh_token |
| 401 | Invalid or expired refresh token | `ErrInvalidToken`, `ErrTokenNotFound` |
| 404 | Token not found | `ErrTokenNotFound` |

#### POST /auth/refresh-tokens

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing or invalid refresh_token |
| 401 | Invalid or expired refresh token | `ErrInvalidToken`, `ErrInvalidTokenClaims` |
| 404 | Token not found | `ErrTokenNotFound` |

#### POST /auth/forgot-password

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing required fields |
| 401 | Invalid email or password | `ErrInvalidEmailOrPassword` |
| 404 | User not found | `ErrUserNotFound` |

#### POST /auth/reset-password

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing required fields, weak password |
| 401 | Password reset failed | `ErrInvalidToken`, `ErrTokenNotFound` |
| 404 | User not found | `ErrUserNotFound` |

#### POST /auth/send-verification-email

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 401 | Please authenticate | Missing or invalid access token |

#### POST /auth/verify-email

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing or invalid token |
| 401 | Verify email failed | `ErrInvalidToken`, `ErrTokenNotFound` |
| 404 | User not found | `ErrUserNotFound` |

#### GET /auth/google-callback

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 401 | Please authenticate | Invalid state or authorization code |

### User Management Endpoints

#### GET /v1/users

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid query parameters | Invalid page, limit, or search parameters |
| 401 | Please authenticate | Missing or invalid access token |
| 403 | You don't have permission to access this resource | User lacks `getUsers` permission |

#### POST /v1/users

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid request body or validation failed | Missing required fields, invalid data |
| 401 | Please authenticate | Missing or invalid access token |
| 403 | You don't have permission to access this resource | User lacks `manageUsers` permission |
| 409 | Email already in use | `ErrEmailAlreadyInUse` |

#### GET /v1/users/:userId

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid user ID format | Invalid UUID format |
| 401 | Please authenticate | Missing or invalid access token |
| 403 | You don't have permission to access this resource | User lacks permission to view this user |
| 404 | User not found | `ErrUserNotFound` |

#### PATCH /v1/users/:userId

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid user ID or request body | Invalid UUID format or no fields to update |
| 401 | Please authenticate | Missing or invalid access token |
| 403 | You don't have permission to access this resource | User lacks permission to update this user |
| 404 | User not found | `ErrUserNotFound` |
| 409 | Email already in use | `ErrEmailAlreadyInUse` |

#### DELETE /v1/users/:userId

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 400 | Invalid user ID format | Invalid UUID format |
| 401 | Please authenticate | Missing or invalid access token |
| 403 | You don't have permission to access this resource | User lacks permission to delete this user |
| 404 | User not found | `ErrUserNotFound` |

### Health Check Endpoint

#### GET /health-check

| HTTP Status | Error Message | Cause |
|-------------|---------------|-------|
| 500 | Health check completed | One or more services (database, memory) are unhealthy |

---

## Validation Errors

Validation errors occur when request data fails validation rules. These are returned with HTTP 400 status.

### Common Validation Rules

#### Email Validation
- Must be valid email format
- Maximum length: 50 characters
- Example: `user@example.com`

#### Password Validation
- Minimum length: 8 characters
- Maximum length: 20 characters
- Must meet strong password requirements (uppercase, lowercase, number, special character)

#### Name Validation
- Maximum length: 50 characters
- Cannot be empty

#### UUID Validation
- Must be valid UUID format
- Example: `123e4567-e89b-12d3-a456-426614174000`

#### Token Validation
- Maximum length: 255 characters
- Must be valid JWT format

### Validation Error Response

```json
{
  "status": "error",
  "message": "Invalid request body or validation failed",
  "traceId": "uuid"
}
```

For detailed validation errors, check the application logs for specific field validation failures.

---

## Error Handling Best Practices

### For API Consumers

1. **Always check the HTTP status code first** - The status code indicates the general category of error
2. **Parse the error message** - The message field provides human-readable details
3. **Use traceId for debugging** - Include the traceId when reporting issues
4. **Handle 401 errors** - Prompt user to re-authenticate
5. **Handle 403 errors** - Show appropriate permission denied message
6. **Handle 404 errors** - Display resource not found message
7. **Handle 429 errors** - Implement backoff/retry logic (when rate limiting is added)
8. **Handle 5xx errors** - Show generic error message and retry

### For Developers

1. **Use domain errors** - Import and use errors from `internal/domain/myerrors/`
2. **Wrap errors appropriately** - Add context when wrapping errors
3. **Log errors with traceId** - Include traceId in all error logs
4. **Return appropriate HTTP status codes** - Map domain errors to correct status codes
5. **Provide clear error messages** - Help users understand and resolve issues
6. **Never expose sensitive data** - Don't include passwords, tokens, or internal details in error messages
7. **Test error paths** - Ensure all error scenarios are tested

---

## Creating New Domain Errors

To add a new domain error:

1. **Create or update error file** in `internal/domain/myerrors/`
2. **Define the error** using `errors.New()`:
   ```go
   var ErrMyNewError = errors.New("descriptive message")
   ```
3. **Import and use** the error in services or repositories
4. **Map to HTTP status** in the handler
5. **Update this documentation** with the new error

Example:
```go
// internal/domain/myerrors/user.go
var ErrUserSuspended = errors.New("user account is suspended")
```

---

## Token Types

The application uses different token types for various purposes:

| Token Type | Purpose | Expires |
|------------|---------|---------|
| `access` | API authentication | 30 minutes (configurable) |
| `refresh` | Token refresh | 7 days (configurable) |
| `resetPassword` | Password reset | 10 minutes (configurable) |
| `verifyEmail` | Email verification | 10 minutes (configurable) |

Token-related errors typically indicate:
- Token has expired
- Token is invalid or malformed
- Token has been revoked
- Token type is incorrect for the operation

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - Endpoint-specific error responses
- [Configuration Options](Configuration-Options.md) - Configuration-related errors
- [Glossary](Glossary.md) - Error handling terminology
