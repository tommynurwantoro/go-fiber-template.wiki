# Architecture Overview

Learn about the layered architecture, dependency injection, and design patterns used in Go Fiber Template.

## Layered Architecture

The application follows a **4-layer architecture** that promotes separation of concerns and testability:

```
┌─────────────────────────────────────────────────────────────┐
│                     Adapter Layer                           │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│   │   REST   │  │ Database │  │  OAuth   │  │  Email   │    │
│   │  Adapter │  │  Adapter │  │  Adapter │  │  Adapter │    │
│   └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer                         │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│   │ Handlers │  │ Services │  │  Models  │  │  Router  │    │
│   └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────┐
│                      Domain Layer                           │
│   ┌──────────┐  ┌──────────┐                                │
│   │ Entities │  │  Errors  │                                │
│   └──────────┘  └──────────┘                                │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────┐
│                    Bootstrap Layer                          │
│         (Dependency Injection & Initialization)             │
└─────────────────────────────────────────────────────────────┘
```

### Layer Responsibilities

**Adapter Layer** (`internal/adapter/`)
- Handles external concerns
- **REST Adapter:** HTTP server, routing, middleware
- **Database Adapter:** Data persistence, migrations
- **OAuth Adapter:** Third-party authentication
- **Email Adapter:** Email sending

**Application Layer** (`internal/application/`)
- Contains business logic
- **Handlers:** HTTP request/response handling
- **Services:** Business rules and workflows
- **Models:** Request/response DTOs
- **Router:** Route definitions

**Domain Layer** (`internal/domain/`)
- Core business entities
- **Entities:** Business objects (User, Token)
- **Errors:** Domain-specific errors

**Bootstrap Layer** (`internal/bootstrap/`)
- Application initialization
- Dependency injection wiring

## Dependency Injection with Gontainer

The application uses [Gontainer](https://github.com/tommynurwantoro/gontainer) for dependency injection.

### How It Works

**1. Define Dependencies** (`internal/bootstrap/adapter.go`)

```go
func NewDatabase(config *config.Config) *gorm.DB {
    // Create database connection
}

func NewRESTAdapter(db *gorm.DB, authService *application.AuthService) *fiber.App {
    // Create Fiber app with dependencies
}
```

**2. Register Services** (`internal/bootstrap/application.go`)

```go
func NewUserService(db *gorm.DB) *application.UserService {
    // Service receives database dependency
}

func NewAuthService(userRepo *application.UserService, tokenService *application.TokenService) *application.AuthService {
    // Service receives other services as dependencies
}
```

**3. Wire Everything** (`internal/bootstrap/bootstrap.go`)

```go
func Bootstrap() (*fiber.App, func()) {
    // Load configuration
    cfg := config.Load()

    // Initialize adapters (bottom-up)
    db := NewDatabase(cfg)
    emailAdapter := NewEmailAdapter(cfg)

    // Initialize services
    tokenService := NewTokenService(cfg)
    userService := NewUserService(db)
    authService := NewAuthService(userService, tokenService)

    // Initialize HTTP adapter
    app := NewRESTAdapter(db, authService, cfg)

    return app, cleanup
}
```

### Benefits

- ✅ **Testability:** Easy to inject mocks
- ✅ **Loose coupling:** Components don't create dependencies
- ✅ **Centralized wiring:** All dependencies in one place
- ✅ **Singleton management:** Gontainer manages instance lifecycles

## Request Flow

Here's how a typical request flows through the layers:

```
┌─────────────────────────────────────────────────────────────┐
│ 1. HTTP Request arrives at Fiber server                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Middleware Chain (Recover → CORS → Helmet → Limiter)     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Router matches route to Handler                          │
│    Example: POST /auth/login → AuthHandler.Login            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Handler validates request & calls Service                │
│    - Validate request body                                  │
│    - Call authService.Login(email, password)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Service executes business logic                          │
│    - Fetch user from repository                             │
│    - Verify password hash                                   │
│    - Generate JWT tokens                                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. Repository/Adapter queries database                      │
│    - db.Where("email = ?", email).First(&user)              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. Response flows back up through layers                    │
│    Database → Service → Handler → HTTP Response             │
└─────────────────────────────────────────────────────────────┘
```

### Example: POST /auth/login

**Handler** (`internal/application/handler/auth_handler.go`)
```go
func (h *AuthHandler) Login(c *fiber.Ctx) error {
    var req model.LoginRequest
    if err := c.BodyParser(&req); err != nil {
        return err
    }

    // Call service layer
    tokens, err := h.authService.Login(req.Email, req.Password)
    if err != nil {
        return err
    }

    return c.JSON(formatter.ResponseSuccess(tokens))
}
```

**Service** (`internal/application/service/auth_service.go`)
```go
func (s *AuthService) Login(email, password string) (*model.Tokens, error) {
    // Query database via repository
    user, err := s.userRepo.GetByEmail(email)
    if err != nil {
        return nil, err
    }

    // Verify password
    if !crypto.ComparePassword(user.Password, password) {
        return nil, myerrors.ErrInvalidCredentials
    }

    // Generate tokens
    tokens := s.tokenService.GenerateTokens(user.ID, user.Role)
    return tokens, nil
}
```

## Design Patterns

### 1. Repository Pattern

Database access is abstracted through repository pattern:

```go
// Interface in domain layer
type UserRepository interface {
    Create(user *domain.User) error
    GetByID(id uuid.UUID) (*domain.User, error)
    GetByEmail(email string) (*domain.User, error)
}

// Implementation in application layer
type UserService struct {
    repo UserRepository
}
```

### 2. Factory Pattern

Handlers and services are created through factory functions:

```go
func NewUserHandler(userService *UserService) *UserHandler {
    return &UserHandler{
        userService: userService,
    }
}
```

### 3. Middleware Pattern

Fiber middleware chain for cross-cutting concerns:

```go
app.Use(middleware.Recover())
app.Use(middleware.CORS())
app.Use(middleware.Helmet())
app.Use(middleware.Limiter())
```

### 4. Dependency Injection

All dependencies are injected, never instantiated directly:

```go
// ❌ Bad: Hard dependency
type UserService struct {
    db *gorm.DB  // Created internally
}

// ✅ Good: Injected dependency
type UserService struct {
    repo UserRepository  // Injected via constructor
}
```

## File Organization

### Where to Put Code?

| Code Type | Location | Example |
|-----------|----------|---------|
| HTTP Handlers | `internal/application/handler/` | `user_handler.go` |
| Business Logic | `internal/application/service/` | `user_service.go` |
| Request/Response DTOs | `internal/application/model/` | `user.go` |
| Domain Entities | `internal/domain/` | `user.go` |
| Database Queries | `internal/adapter/database/` | `user_repository.go` |
| Middleware | `internal/pkg/middleware/` | `auth.go` |
| Utilities | `internal/pkg/` | `crypto/bcrypt.go` |

## Key Principles

1. **Layer Separation:** Never skip layers (e.g., handler → database)
2. **Dependency Injection:** Always inject dependencies via constructor
3. **Interface Segmentation:** Define interfaces in domain layer
4. **Single Responsibility:** Each component has one job
5. **Testability:** Design for easy testing with mocks

## Next Steps

- 🎓 [Learn Core Concepts](Core-Concepts)
- 🛠️ [Follow How-to Guides](How-to-Guides)
