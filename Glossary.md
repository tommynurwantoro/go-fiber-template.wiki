# Glossary

This page provides definitions for terminology, acronyms, and concepts used throughout the go-fiber-template project.

---

## A

### Adapter
A component that implements a port (interface) to connect the application core to external systems. Adapters handle technical concerns like database access, HTTP, email, etc.

**See also:** Port, Repository, Hexagonal Architecture

### Access Token
A short-lived JWT token used to authenticate API requests. Must be included in the `Authorization` header as `Bearer <token>`.

**Expires:** 30 minutes (configurable via `jwt.expire`)

**See also:** JWT, Refresh Token, Token

### Application Layer
The layer between the domain and presentation layers. Contains services (business logic), handlers (controllers), models (DTOs), and routers.

**Location:** `internal/application/`

**See also:** Domain Layer, Adapter Layer, Layered Architecture

### Authentication
The process of verifying the identity of a user or system. This project uses JWT-based authentication.

**See also:** Authorization, JWT, Middleware

### Authorization
The process of determining what actions an authenticated user is permitted to perform. Implemented using role-based permissions.

**See also:** Authentication, Role, Permission

---

## B

### Bcrypt
A password hashing function used by the application to securely store user passwords. Implemented in `internal/pkg/crypto/`.

**See also:** Password Hashing, Security

### Bearer Token
A security token with the property that anyone possessing the token (a "bearer") can use it to access protected resources.

**Usage:** `Authorization: Bearer <access_token>`

**See also:** JWT, Access Token

---

## C

### Clean Architecture
An architectural pattern that emphasizes separation of concerns and dependency inversion. This project implements a variant combining clean architecture with hexagonal architecture principles.

**See also:** Hexagonal Architecture, Layered Architecture

### Context
A Go standard library type (`context.Context`) used to carry deadlines, cancellation signals, and request-scoped values across API boundaries and between processes.

**Usage:** All service methods use `context.Context` instead of framework-specific types.

### Controller
See Handler

---

## D

### Dependency Injection (DI)
A design pattern where dependencies are provided to a class rather than created within it. This project uses `gontainer` for compile-time dependency injection.

**Location:** `internal/bootstrap/`

**See also:** DI Container, Service Locator

### DI Container
A component that manages object creation and dependency injection. This project uses `gontainer` with struct tag-based injection.

**Example:**
```go
type UserServiceImpl struct {
    UserRepository repository.UserRepository `inject:"userRepository"`
    Validator      validator.Validator       `inject:"validator"`
}
```

**See also:** Dependency Injection, Inversion of Control

### DTO (Data Transfer Object)
An object that carries data between processes. In this project, DTOs are used for request/response models.

**Location:** `internal/application/model/`

**See also:** Request Model, Response Model

### Domain Layer
The core business logic layer that contains domain entities, repository interfaces (ports), and domain errors. Framework-independent and contains no technical details.

**Location:** `internal/domain/`

**See also:** Application Layer, Adapter Layer, Domain-Driven Design

### Domain-Driven Design (DDD)
An approach to software development that focuses on the core domain and domain logic. This project incorporates DDD concepts like entities, repositories, and domain errors.

**See also:** Domain Layer, Domain Error, Repository Pattern

### Domain Error
An error that represents a business rule violation or domain-specific failure condition. Defined in `internal/domain/myerrors/`.

**See also:** Error Codes

---

## E

### Entity
A domain object with a unique identity. In this project, entities are defined in `internal/domain/` (e.g., `User`, `Token`).

**See also:** Domain Layer, Value Object

### Environment Variable
A variable that is set outside of the application and used to configure behavior. Can override values from `config.yaml`.

**See also:** Configuration, .env

---

## F

### Fiber
A Go web framework inspired by Express JS. Used for HTTP server, routing, and middleware.

**Documentation:** https://docs.gofiber.io/

### Framework-Free Services
A design principle where services use standard library types (like `context.Context`) instead of framework-specific types. This makes services reusable across different contexts (HTTP, gRPC, CLI, message queues).

**Example:**
```go
func (u *UserServiceImpl) CreateUser(ctx context.Context, req *model.CreateUserRequest) (*domain.User, error)
```

**See also:** Service, Application Layer

---

## G

### GORM
Go Object-Relational Mapping library. Used for database operations in the repository implementations.

**Documentation:** https://gorm.io/

**See also:** Repository, Database Adapter

---

## H

### Handler
A component that handles HTTP requests and responses. Equivalent to "controllers" in other frameworks. Handlers coordinate between HTTP and services.

**Location:** `internal/application/handler/`

**See also:** Service, Router, Controller

### Hexagonal Architecture
Also known as "Ports and Adapters" architecture. Separates the application core (domain) from external concerns through well-defined interfaces (ports) and implementations (adapters).

**See also:** Adapter, Port, Clean Architecture

### HTTP Status Code
A standardized response code indicating the result of an HTTP request.

**Common codes:**
- `200` - OK
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `409` - Conflict
- `500` - Internal Server Error

**See also:** Error Codes

---

## I

### Interface
A Go type that defines a set of method signatures. Used extensively for ports (repository interfaces) to enable dependency inversion.

**Example:**
```go
type UserRepository interface {
    CreateUser(ctx context.Context, user *domain.User) error
    GetUserByID(ctx context.Context, id string) (*domain.User, error)
}
```

**See also:** Port, Repository Pattern, Dependency Inversion

### Inversion of Control (IoC)
A principle where the control of object creation and lifecycle is inverted from the caller to a container or framework.

**See also:** Dependency Injection, DI Container

---

## J

### JWT (JSON Web Token)
A compact, URL-safe means of representing claims to be transferred between two parties. Used for authentication and authorization in this project.

**Components:**
- Header: Algorithm and token type
- Payload: Claims (user ID, expiration, etc.)
- Signature: Cryptographic signature

**Documentation:** https://jwt.io/

**See also:** Access Token, Refresh Token, Authentication

---

## L

### Layered Architecture
An architectural pattern that organizes code into layers with clear responsibilities. This project uses: Domain → Application → Adapter layers.

**See also:** Clean Architecture, Hexagonal Architecture

---

## M

### Middleware
Code that executes before or after the HTTP handler. Used for cross-cutting concerns like authentication, logging, and error handling.

**Location:** `internal/pkg/middleware/`

**Example:** `AuthMiddleware.JWTAuth()` checks for valid JWT tokens.

**See also:** Authentication, Handler, Fiber

### Mock
A simulated object that mimics the behavior of a real object in controlled ways. Used for testing. Generated using `mockgen`.

**Location:** `**/mocks/`

**See also:** Unit Testing, Test Suite

### Model
In this project, "model" typically refers to DTOs (Data Transfer Objects) for requests and responses.

**Location:** `internal/application/model/`

**See also:** DTO, Entity

---

## O

### OAuth2
An open standard for authorization. This project supports Google OAuth2 for social login.

**Endpoints:** `/auth/google`, `/auth/google-callback`

**See also:** Google Login, Authentication

---

## P

### Permission
A specific action that a role is allowed to perform. Defined in `config/roles.go`.

**Example Permissions:**
- `getUsers` - Can list and view users
- `manageUsers` - Can create, update, and delete users

**See also:** Role, Authorization

### Port
An interface that defines a contract between the application core and external systems. Implemented by adapters.

**Location:** `internal/domain/repository/`

**See also:** Adapter, Repository Interface, Hexagonal Architecture

### PostgreSQL
The relational database management system used by this application.

**See also:** Database, GORM, Migration

---

## R

### Refresh Token
A long-lived JWT token used to obtain new access tokens without requiring re-authentication.

**Expires:** 7 days (configurable via `jwt.refresh_expire`)

**See also:** Access Token, JWT

### Repository
A component that provides an abstraction over data access. Follows the Repository Pattern with interfaces (ports) and implementations (adapters).

**Interface (Port):** `internal/domain/repository/`
**Implementation (Adapter):** `internal/adapter/database/repository/`

**See also:** Repository Pattern, Port, Adapter

### Repository Pattern
A design pattern that mediates between the domain and data mapping layers, acting like an in-memory domain object collection.

**Benefits:**
- Separates business logic from data access
- Enables testing with mocks
- Centralizes data access logic

**See also:** Repository, Adapter, Domain Layer

### REST (Representational State Transfer)
An architectural style for distributed systems. This project implements RESTful APIs with standard HTTP methods (GET, POST, PATCH, DELETE).

**See also:** API, HTTP, Endpoint

### Role
A collection of permissions assigned to users. Used for authorization decisions.

**Available Roles:**
- `user` - No special permissions
- `admin` - Can manage users

**Location:** `config/roles.go`

**See also:** Permission, Authorization

### Router
A component that maps HTTP endpoints to handlers. Defines the API surface of the application.

**Location:** `internal/application/router/`

**See also:** Handler, Endpoint, Route

### Route
A mapping between an HTTP endpoint (method + path) and a handler function.

**Example:** `GET /v1/users` → `UserHandler.GetUsers`

**See also:** Router, Handler, Endpoint

---

## S

### Service
A component that contains business logic (use cases). Services are framework-free and operate on domain entities.

**Location:** `internal/application/service/`

**Example:** `UserService`, `TokenService`, `AuthService`

**See also:** Use Case, Business Logic, Framework-Free Services

### Swagger
A tool for documenting REST APIs. This project uses Swagger annotations to generate interactive API documentation.

**Access:** `http://localhost:8888/v1/docs/` (development only)

**See also:** OpenAPI, API Documentation

---

## T

### Token
A secure string used for authentication. This project uses JWT tokens for various purposes.

**Types:**
- Access Token - API authentication
- Refresh Token - Token refresh
- Reset Password Token - Password reset flow
- Verify Email Token - Email verification flow

**See also:** JWT, Access Token, Refresh Token

### Token Type
A classification that indicates the purpose of a token.

**Defined in:** `config/tokens.go`

**Types:**
- `access` - For API access
- `refresh` - For token refresh
- `resetPassword` - For password reset
- `verifyEmail` - For email verification

**See also:** Token, JWT

---

## U

### Unit Testing
Testing individual components in isolation. This project uses `testify/suite` with mocks for unit tests.

**Location:** `**/*_test.go`

**See also:** Mock, Test Suite, Integration Testing

### Use Case
A specific business capability or user story. Implemented as service methods.

**Examples:**
- Register a new user
- Authenticate user
- Reset password

**See also:** Service, Business Logic

---

## V

### Validation
The process of ensuring data meets specified requirements. This project uses `go-playground/validator` for request validation.

**Location:** `internal/pkg/validator/`

**Examples:**
- Email format validation
- Password strength validation
- Required field validation

**See also:** Custom Validator, Request Model

### Value Object
An object that is identified by its attributes rather than a unique identity. Unlike entities, two value objects with the same attributes are considered equal.

**See also:** Entity, Domain Layer

---

## W

### Webhook
A HTTP callback that provides real-time notification of events. (Not currently implemented in this project but commonly used for integrations.)

---

## Acronyms Quick Reference

| Acronym | Full Term | Description |
|---------|-----------|-------------|
| API | Application Programming Interface | Set of protocols for building software |
| CRUD | Create, Read, Update, Delete | Basic data operations |
| DAL | Data Access Layer | Layer handling data persistence |
| DI | Dependency Injection | Pattern for providing dependencies |
| DDD | Domain-Driven Design | Approach focusing on domain logic |
| DTO | Data Transfer Object | Object carrying data between processes |
| GORM | Go Object-Relational Mapping | Go ORM library |
| HTTP | Hypertext Transfer Protocol | Foundation of web communication |
| IoC | Inversion of Control | Design principle for object creation |
| JWT | JSON Web Token | Compact, secure token format |
| OAuth2 | Open Authorization 2.0 | Authorization framework |
| ORM | Object-Relational Mapping | Technique for converting data |
| REST | Representational State Transfer | Architectural style for APIs |
| SQL | Structured Query Language | Language for relational databases |
| UUID | Universally Unique Identifier | 128-bit unique identifier |
| YAML | YAML Ain't Markup Language | Human-readable data serialization |

---

## Architecture Terms Quick Reference

| Term | Definition | Location |
|------|------------|----------|
| Adapter | Implements a port to connect to external systems | `internal/adapter/` |
| Domain | Core business logic, entities, and ports | `internal/domain/` |
| Application | Services, handlers, DTOs, and routers | `internal/application/` |
| Port | Interface defining contract for adapters | `internal/domain/repository/` |
| Repository | Data access abstraction | Port: `internal/domain/repository/`<br>Impl: `internal/adapter/database/repository/` |
| Service | Business logic implementation | `internal/application/service/` |
| Handler | HTTP request/response handlers | `internal/application/handler/` |
| Middleware | Cross-cutting request processing | `internal/pkg/middleware/` |

---

## Related Documentation

- [Architecture Overview](../getting-started/Architecture-Overview.md) - Detailed architecture explanation
- [API Endpoints](API-Endpoints.md) - API terminology and concepts
- [Configuration Options](Configuration-Options.md) - Configuration terminology
- [Error Codes](Error-Codes.md) - Error handling terminology
