# Architecture Overview

> [!TIP]
> **Level:** 🔴 Advanced | **Time:** 30 minutes to read

Deep dive into the Go Fiber Template's architecture.

## Overview

This template uses **layered architecture** with elements of **hexagonal architecture** (ports and adapters). The design promotes separation of concerns, testability, and maintainability.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Presentation Layer"
        A[HTTP Routes] --> B[Handlers]
    end

    subgraph "Application Layer"
        B --> C[Services]
        C --> D[Request/Response Models]
    end

    subgraph "Domain Layer"
        C --> E[Repository Interfaces]
        E --> F[Domain Entities]
        F --> G[Domain Errors]
    end

    subgraph "Adapter Layer"
        E --> H[Repository Implementations]
        H --> I[(PostgreSQL)]
        C --> J[Email Adapter]
        C --> K[OAuth Adapter]
    end

    subgraph "Infrastructure"
        L[DI Container] --> C
        L --> H
        M[Middleware] --> A
    end
```

## Layer Responsibilities

### 1. Presentation Layer (`internal/application/handler/`, `internal/application/router/`)

**Responsibility:** Handle HTTP requests/responses

- Parse request bodies
- Validate basic HTTP concerns
- Call services
- Format responses
- Define Swagger annotations

**Example:**
```go
func (h *UserHandler) GetUser(c *fiber.Ctx) error {
    id, _ := c.ParamsInt("userId")
    user, err := h.UserService.GetUser(c.Context(), id)
    if err != nil {
        return formatter.Error(c, fiber.StatusNotFound, err.Error())
    }
    return formatter.Success(c, user, "User retrieved", fiber.StatusOK)
}
```

### 2. Application Layer (`internal/application/service/`)

**Responsibility:** Business logic and use cases

- Implement business rules
- Coordinate between repositories
- Validate business constraints
- **Framework-independent** (uses `context.Context`)

**Key Principle:** Services don't know about Fiber, HTTP, or any framework.

**Example:**
```go
func (s *UserServiceImpl) CreateUser(ctx context.Context, req *model.CreateUserRequest) (*domain.User, error) {
    // Business logic
    if err := s.Validator.Validate(ctx, req); err != nil {
        return nil, err
    }

    // Check if user exists
    existing, _ := s.UserRepository.GetByEmail(ctx, req.Email)
    if existing != nil {
        return nil, domain.ErrEmailAlreadyInUse
    }

    // Create user
    user := &domain.User{
        Name:  req.Name,
        Email: req.Email,
    }

    if err := s.UserRepository.Create(ctx, user); err != nil {
        return nil, err
    }

    return user, nil
}
```

### 3. Domain Layer (`internal/domain/`)

**Responsibility:** Core business concepts

- **Entities** (User, Token, etc.)
- **Repository interfaces** (ports)
- **Domain errors**

This layer has **no dependencies** on outer layers.

**Repository as Port:**
```go
// Interface in domain layer
type UserRepository interface {
    Create(ctx context.Context, user *domain.User) error
    GetByID(ctx context.Context, id string) (*domain.User, error)
    // ...
}
```

### 4. Adapter Layer (`internal/adapter/`)

**Responsibility:** Implement interfaces for external concerns

- **Database adapters** (GORM implementations)
- **Email adapters** (SMTP, Mailgun, etc.)
- **OAuth adapters** (Google, Facebook, etc.)

**Repository Implementation:**
```go
// Implementation in adapter layer
type UserRepositoryImpl struct {
    db database.DatabaseAdapter  // External dependency
}

func (r *UserRepositoryImpl) Create(ctx context.Context, user *domain.User) error {
    return r.db.WithContext(ctx).Create(user).Error
}
```

## Hexagonal Architecture (Ports & Adapters)

The template applies hexagonal architecture principles:

### Ports (Interfaces)

Defined in the domain layer, they define **what** can be done.

```go
// Port: What the domain needs
type UserRepository interface {
    Create(ctx context.Context, user *domain.User) error
}
```

### Adapters (Implementations)

Implement ports for specific technologies.

```go
// Adapter: How it's done with GORM
type UserRepositoryImpl struct {
    db *gorm.DB
}

func (r *UserRepositoryImpl) Create(ctx context.Context, user *domain.User) error {
    return r.db.WithContext(ctx).Create(user).Error
}

// Could have another adapter for MongoDB, etc.
type MongoUserRepositoryImpl struct {
    client *mongo.Client
}
```

### Benefits

1. **Swap implementations** without changing business logic
2. **Test in isolation** with mocks
3. **Framework agnostic** services
4. **Clear dependencies**

## Dependency Injection

The template uses `gontainer` for dependency injection:

### Registration

**File:** `internal/bootstrap/adapter.go`

```go
func (a *adapterContainer) registerAdapters() {
    // Database
    a.appContainer.RegisterSingleton("database", func() interface{} {
        return database.NewDatabase(config.Config.Database)
    })

    // Repository
    a.appContainer.RegisterScoped("userRepository", func() interface{} {
        db := a.appContainer.Get("database").(database.DatabaseAdapter).GetDB()
        return repository.NewUserRepository(db)
    })
}
```

### Injection

Services use struct tags for automatic injection:

```go
type UserServiceImpl struct {
    UserRepository repository.UserRepository `inject:"userRepository"`
    Validator      validator.Validator       `inject:"validator"`
}

// Container automatically injects dependencies when calling Ready()
```

### Injection Lifecycle

| Scope | Behavior |
|-------|----------|
| Singleton | One instance for app lifetime |
| Scoped | One instance per request |

## Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant Router
    participant Middleware
    participant Handler
    participant Service
    participant Repository
    participant Database

    Client->>Router: HTTP GET /users/1
    Router->>Middleware: Auth check
    Middleware->>Handler: Pass through
    Handler->>Service: GetUser(ctx, 1)
    Service->>Repository: GetByID(ctx, 1)
    Repository->>Database: SELECT * FROM users
    Database-->>Repository: User row
    Repository-->>Service: domain.User
    Service-->>Handler: domain.User
    Handler-->>Client: JSON response
```

## Error Handling

### Centralized Error Handling

**File:** `internal/adapter/rest/error_handler.go`

All errors flow through a central handler for consistent responses.

**Domain Errors:**

```go
// internal/domain/myerrors/errors.go
var ErrUserNotFound = errors.New("user not found")
var ErrEmailAlreadyInUse = errors.New("email already in use")
```

**Error Response Format:**

```json
{
  "status": "error",
  "message": "user not found",
  "traceId": "abc-123"
}
```

## Testing Strategy

### Unit Tests

Test layers in isolation using mocks.

**Service Test:**
```go
func TestUserService_GetUser(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()

    mockRepo := mocks.NewMockUserRepository(ctrl)
    mockRepo.EXPECT().GetByID(gomock.Any(), int64(1)).Return(&domain.User{Name: "Test"}, nil)

    service := NewUserService(mockRepo, validator)
    user, err := service.GetUser(context.Background(), 1)

    assert.NoError(t, err)
    assert.Equal(t, "Test", user.Name)
}
```

### Integration Tests

Test with real database (in-memory SQLite).

**Repository Test:**
```go
func TestUserRepository_Create(t *testing.T) {
    db := setupTestDB()  // In-memory SQLite
    repo := NewUserRepository(db)

    user := &domain.User{Name: "Test", Email: "test@example.com"}
    err := repo.Create(context.Background(), user)

    assert.NoError(t, err)
    assert.NotZero(t, user.ID)
}
```

## Design Decisions

### Why `context.Context` instead of `*fiber.Ctx`?

Services are **framework-agnostic**. This allows:

1. Reuse services in CLI commands
2. Reuse services in message queues
3. Test without HTTP context
4. Swap Fiber for another framework

### Why Repository Interfaces?

1. **Testability:** Mock easily
2. **Flexibility:** Swap implementations
3. **Clear contracts:** Defined behavior

### Why Dependency Injection?

1. **Explicit dependencies:** Clear what's needed
2. **Testability:** Inject mocks
3. **Loose coupling:** Easy to swap implementations

## File Organization

```
internal/
├── adapter/              # External implementations
│   ├── database/        # GORM, repositories
│   ├── email/           # SMTP
│   ├── oauth/           # OAuth2
│   └── rest/            # Fiber setup
├── application/         # Application orchestration
│   ├── handler/         # HTTP handlers
│   ├── model/           # DTOs
│   ├── router/          # Routes
│   └── service/         # Business logic
├── bootstrap/           # DI container
├── domain/              # Core business logic
│   ├── repository/      # Interfaces (ports)
│   └── myerrors/        # Domain errors
└── pkg/                 # Shared utilities
    ├── crypto/          # Password hashing
    ├── formatter/       # Response formatting
    ├── middleware/      # Auth, logging
    ├── token/           # JWT utilities
    └── validator/       # Request validation
```

## Key Principles

1. **Dependencies point inward:** Outer layers depend on inner layers
2. **Framework independence:** Core logic doesn't know about frameworks
3. **Interface segregation:** Small, focused interfaces
4. **Single responsibility:** Each layer has one job
5. **Testability:** Everything can be mocked

## See Also

- [Development Setup](Development-Setup) - Setting up your dev environment
- [Testing Strategy](Testing-Strategy) - Writing tests
- [Mock Generation](Mock-Generation) - Using mockgen
