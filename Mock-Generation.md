# Mock Generation

> 🟢 **Beginner** | **5 minutes**

> A quick guide to generating and managing mocks using `go:generate` and `mockgen` in the go-fiber-template project.

## Overview

This project uses [gomock](https://github.com/golang/mock) for generating mock objects used in testing. Mocks are automatically generated from interfaces using the `mockgen` tool.

## Prerequisites

Install `mockgen`:

```bash
go install github.com/golang/mock/mockgen@latest
```

Verify installation:

```bash
mockgen --version
```

## go:generate Directives

### Adding Mock Directives

Add a `go:generate` directive above any interface definition:

```go
//go:generate mockgen -source=user_service.go -destination=mocks/user_service_mock.go -package=mocks
package service

type UserService interface {
    CreateUser(ctx context.Context, req *model.CreateUserRequest) (*domain.User, error)
    GetUser(ctx context.Context, id uint) (*domain.User, error)
}
```

### Directive Format

```
//go:generate mockgen -source=<source_file> -destination=<output_file> -package=<package_name>
```

**Parameters:**
- `-source`: Source file containing the interface
- `-destination`: Output file for the generated mock
- `-package`: Package name for the generated mock

## Repository Mocks

### Repository Interface

```go
//go:generate mockgen -source=user_repository.go -destination=../../adapter/database/repository/mocks/user_repository_mock.go -package=mocks
package repository

import (
    "context"
    "github.com/tommynurwantoro/gofiber-template/internal/domain"
)

type UserRepository interface {
    Create(ctx context.Context, user *domain.User) error
    GetByID(ctx context.Context, id uint) (*domain.User, error)
    GetByEmail(ctx context.Context, email string) (*domain.User, error)
}
```

### Generated Mock Location

Repository mocks are generated in:
```
internal/adapter/database/repository/mocks/
```

## Service Mocks

### Service Interface

```go
//go:generate mockgen -source=user_service.go -destination=mocks/user_service_mock.go -package=mocks
package service

import (
    "context"
    "github.com/tommynurwantoro/gofiber-template/internal/application/model"
    "github.com/tommynurwantoro/gofiber-template/internal/domain"
)

type UserService interface {
    CreateUser(ctx context.Context, req *model.CreateUserRequest) (*domain.User, error)
    GetUser(ctx context.Context, id uint) (*domain.User, error)
}
```

### Generated Mock Location

Service mocks are generated in:
```
internal/application/service/mocks/
```

## Generating Mocks

### Generate All Mocks

Run `go generate` recursively from the project root:

```bash
go generate ./...
```

### Generate Specific Package

Generate mocks for a specific package:

```bash
go generate ./internal/application/service
go generate ./internal/adapter/database/repository
```

### Generate Single File

Generate mock for a specific file:

```bash
go generate internal/application/service/user_service.go
```

## Using Generated Mocks

### Import Mocks

```go
import (
    "testing"
    "github.com/golang/mock/gomock"
    "github.com/tommynurwantoro/gofiber-template/internal/application/service/mocks"
)
```

### Setup Mock Controller

```go
func (s *userServiceTestSuite) SetupTest() {
    s.mockCtrl = gomock.NewController(s.T())
    s.mockRepo = mocks.NewMockUserRepository(s.mockCtrl)
}
```

### Define Expectations

```go
func (s *userServiceTestSuite) TestCreateUser_Success() {
    // Setup expectation
    s.mockRepo.EXPECT().
        GetByEmail(gomock.Any(), "test@example.com").
        Return(nil, myerrors.ErrUserNotFound)

    s.mockRepo.EXPECT().
        Create(gomock.Any(), gomock.Any()).
        Return(nil)

    // Test code
    req := &model.CreateUserRequest{
        Email: "test@example.com",
    }

    result, err := s.service.CreateUser(context.Background(), req)

    // Assertions
    s.NoError(err)
    s.NotNil(result)
}
```

### Cleanup

```go
func (s *userServiceTestSuite) TearDownTest() {
    s.mockCtrl.Finish()
}
```

## Mock Patterns

### 1. Simple Return

```go
s.mockRepo.EXPECT().
    GetByID(gomock.Any(), uint(1)).
    Return(&domain.User{ID: 1}, nil)
```

### 2. Argument Matching

```go
// Match any argument
s.mockRepo.EXPECT().
    Create(gomock.Any(), gomock.Any()).
    Return(nil)

// Match specific value
s.mockRepo.EXPECT().
    GetByEmail(gomock.Any(), "test@example.com").
    Return(nil, myerrors.ErrUserNotFound)

// Match using custom matcher
s.mockRepo.EXPECT().
    Create(gomock.Any(), gomock.Cond(func(x interface{}) bool {
        user := x.(*domain.User)
        return user.Email == "test@example.com"
    })).
    Return(nil)
```

### 3. Multiple Calls

```go
// Same call multiple times
s.mockRepo.EXPECT().
    GetByID(gomock.Any(), uint(1)).
    Return(&domain.User{ID: 1}, nil).
    Times(3)
```

### 4. Ordered Calls

```go
order := gomock.NewController(s.T())
defer order.Finish()

repo := mocks.NewMockUserRepository(order)

repo.EXPECT().
    GetByEmail(gomock.Any(), "test@example.com").
    Return(nil, myerrors.ErrUserNotFound)

repo.EXPECT().
    Create(gomock.Any(), gomock.Any()).
    Return(nil)

gomock.InOrder(
    repo.EXPECT().GetByEmail(gomock.Any(), "test@example.com"),
    repo.EXPECT().Create(gomock.Any(), gomock.Any()),
)
```

### 5. Return Functions

```go
// Dynamic return based on input
s.mockRepo.EXPECT().
    Create(gomock.Any(), gomock.Any()).
    Do(func(ctx context.Context, user *domain.User) {
        user.ID = 1
    }).
    Return(nil)
```

## Regenerating Mocks

### When to Regenerate

Regenerate mocks when:
- Adding new methods to interfaces
- Changing method signatures
- Adding new interfaces
- Updating mockgen version

### Regeneration Process

1. **Update the interface**:
   ```go
   type UserService interface {
       CreateUser(ctx context.Context, req *model.CreateUserRequest) (*domain.User, error)
       GetUser(ctx context.Context, id uint) (*domain.User, error)
       DeleteUser(ctx context.Context, id uint) error  // New method
   }
   ```

2. **Regenerate mocks**:
   ```bash
   go generate ./internal/application/service
   ```

3. **Update tests**:
   ```go
   s.mockRepo.EXPECT().
       DeleteUser(gomock.Any(), uint(1)).
       Return(nil)
   ```

## Common Issues

### Issue: Mock Not Found

```
cannot find package "github.com/tommynurwantoro/gofiber-template/internal/.../mocks"
```

**Solution:** Generate mocks first
```bash
go generate ./...
```

### Issue: Outdated Mock

```
panic: missing call(s) to *MockUserRepository.GetByID
```

**Solution:** Regenerate mocks after interface changes
```bash
go generate ./internal/adapter/database/repository
```

### Issue: Import Cycle

```
import cycle not allowed
```

**Solution:** Ensure mock package doesn't import the package it's mocking

## Best Practices

### 1. Organize Mocks

Keep mocks in a dedicated `mocks/` directory:
```
internal/
  application/
    service/
      user_service.go
      mocks/
        user_service_mock.go
```

### 2. Commit Generated Mocks

Commit generated mocks to version control:
- Ensures all contributors use the same mock version
- Avoids regeneration issues
- Simplifies CI/CD pipeline

### 3. Use Descriptive Names

```go
// Good
mockUserRepo := mocks.NewMockUserRepository(ctrl)
mockValidator := mocks.NewMockValidator(ctrl)

// Bad
repo := mocks.NewMockUserRepository(ctrl)
v := mocks.NewMockValidator(ctrl)
```

### 4. Clear Expectations

```go
// Good - Clear expectations
s.mockRepo.EXPECT().
    GetByID(gomock.Any(), uint(1)).
    Return(&domain.User{ID: 1}, nil)

// Bad - No expectations
result, _ := s.service.GetUser(ctx, 1)
```

### 5. Cleanup Properly

```go
func (s *suiteTestSuite) TearDownTest() {
    s.mockCtrl.Finish()  // Verify all expectations met
}
```

## Quick Reference

### Essential Commands

```bash
# Generate all mocks
go generate ./...

# Generate specific package
go generate ./internal/application/service

# Install mockgen
go install github.com/golang/mock/mockgen@latest

# Check mockgen version
mockgen --version
```

### Mock Directive Template

```go
//go:generate mockgen -source=<file> -destination=<output> -package=<package>
```

### Test Setup Template

```go
type serviceTestSuite struct {
    suite.Suite
    mockCtrl *gomock.Controller
    mockRepo  *mocks.MockRepository
    service   Service
}

func (s *serviceTestSuite) SetupTest() {
    s.mockCtrl = gomock.NewController(s.T())
    s.mockRepo = mocks.NewMockRepository(s.mockCtrl)
}

func (s *serviceTestSuite) TearDownTest() {
    s.mockCtrl.Finish()
}
```

## Related Documentation

- [Testing Strategy](./Testing-Strategy.md) - Using mocks in tests
- [Architecture Overview](./Architecture-Overview.md) - Understanding mock interfaces
- [Code Review Guidelines](./Code-Review-Guidelines.md) - Reviewing mock usage

## Additional Resources

- [gomock Documentation](https://github.com/golang/mock)
- [Go Generate](https://blog.golang.org/generate)
- [Testify Mocks](https://github.com/stretchr/testify/tree/master/mock)
