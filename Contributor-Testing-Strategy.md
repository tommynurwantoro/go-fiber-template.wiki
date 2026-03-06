# Testing Strategy

> 🟡 **Intermediate** | **15 minutes**

> Comprehensive testing guide covering unit tests, integration tests, and best practices for maintaining code quality in the go-fiber-template project.

## Overview

This project uses a layered testing approach with multiple testing tools and frameworks to ensure code reliability and maintainability.

## Testing Stack

- ** testify/suite** - Test suite structure and assertions
- ** gomock** - Mock generation and management
- ** testify/mock** - Additional mocking capabilities
- ** SQLite (in-memory)** - Integration test database
- ** go test** - Standard Go testing framework

## Test Structure

### Directory Layout

```
internal/
  adapter/
    database/
      repository/
        user_repository_test.go    # Repository tests
        mocks/                      # Generated mocks
  application/
    service/
      user_service_test.go          # Service tests
      mocks/                        # Generated mocks
```

### Test Suite Pattern

Tests use `testify/suite` for consistent setup and teardown:

```go
type userServiceTestSuite struct {
    suite.Suite
    mockCtrl       *gomock.Controller
    mockRepo       *mocks.MockUserRepository
    mockValidator  *mocks.MockValidator
    service        service.UserService
}

func (s *userServiceTestSuite) SetupTest() {
    s.mockCtrl = gomock.NewController(s.T())
    s.mockRepo = mocks.NewMockUserRepository(s.mockCtrl)
    s.mockValidator = mocks.NewMockValidator(s.mockCtrl)

    s.service = service.NewUserServiceImpl(s.mockRepo, s.mockValidator)
}

func (s *userServiceTestSuite) TearDownTest() {
    s.mockCtrl.Finish()
}

func TestUserServiceSuite(t *testing.T) {
    suite.Run(t, new(userServiceTestSuite))
}
```

## Unit Tests

### Service Layer Tests

Test business logic in isolation with mocked dependencies:

```go
func (s *userServiceTestSuite) TestCreateUser_Success() {
    // Arrange
    req := &model.CreateUserRequest{
        Email:    "test@example.com",
        Password: "SecurePass123!",
        Name:     "Test User",
    }

    s.mockValidator.EXPECT().
        Validate(req).
        Return(nil)

    s.mockRepo.EXPECT().
        GetByEmail(gomock.Any(), req.Email).
        Return(nil, myerrors.ErrUserNotFound)

    s.mockRepo.EXPECT().
        Create(gomock.Any(), gomock.Any()).
        Return(&domain.User{
            ID:    1,
            Email: req.Email,
            Name:  req.Name,
        }, nil)

    // Act
    result, err := s.service.CreateUser(context.Background(), req)

    // Assert
    s.NoError(err)
    s.Equal(uint(1), result.ID)
    s.Equal(req.Email, result.Email)
}
```

### Repository Layer Tests

Test data access with in-memory database:

```go
type userRepositoryTestSuite struct {
    suite.Suite
    gormDB *gorm.DB
    db     *database.DatabaseAdapter
    repo   repository.UserRepository
}

func (s *userRepositoryTestSuite) SetupTest() {
    // Create in-memory SQLite database
    db, err := gorm.Open(sqlite.Open("file::memory:?cache=shared"), &gorm.Config{})
    s.Require().NoError(err)

    // Auto-migrate schema
    err = db.AutoMigrate(&domain.User{})
    s.Require().NoError(err)

    s.gormDB = db
    s.db = database.NewGormDatabaseAdapter(db)
    s.repo = repository.NewUserRepository(s.db)
}

func (s *userRepositoryTestSuite) TestCreateUser_Success() {
    // Arrange
    user := &domain.User{
        Email:    "test@example.com",
        Password: "$2a$10$hashed",
        Name:     "Test User",
    }

    // Act
    err := s.repo.Create(context.Background(), user)

    // Assert
    s.NoError(err)
    s.NotZero(user.ID)
}
```

## Integration Tests

### Database Integration

Use SQLite in-memory database for integration tests:

```go
func (s *integrationTestSuite) SetupTest() {
    // Create test database
    db, err := sql.Open("sqlite3", "file::memory:?cache=shared")
    s.Require().NoError(err)

    // Run migrations
    err = migrations.Run(db, "up")
    s.Require().NoError(err)
}
```

### API Integration Tests

Test HTTP endpoints with Fiber test utilities:

```go
func (s *handlerTestSuite) TestGetUsers_Success() {
    // Arrange
    app := fiber.New()
    handler.SetupRoutes(app)

    // Create test user
    testUser := createTestUser(s.db)

    // Act
    req := httptest.NewRequest("GET", "/api/users", nil)
    req.Header.Set("Authorization", "Bearer "+generateToken(testUser.ID))
    resp, err := app.Test(req)

    // Assert
    s.NoError(err)
    s.Equal(200, resp.StatusCode)
}
```

## Running Tests

### Makefile Commands

```bash
# Run all tests
make tests

# Run specific test suite
make tests-TestUserModel
make tests-TestUserService

# Run with gotestsum formatting
make testsum

# Run with coverage
go test ./... -cover

# Run with coverage report
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out
```

### Running Specific Tests

```bash
# Run all tests in a package
go test ./internal/application/service

# Run specific test function
go test -run TestCreateUser_Success ./internal/application/service

# Run tests with verbose output
go test -v ./internal/application/service

# Run tests with race detection
go test -race ./...
```

## Test Coverage

### Coverage Thresholds

Aim for:
- **Core domain logic**: 80%+ coverage
- **Service layer**: 70%+ coverage
- **Repository layer**: 60%+ coverage
- **Handler layer**: 50%+ coverage

### Coverage Reports

```bash
# Generate coverage report
go test ./... -coverprofile=coverage.out

# View coverage in browser
go tool cover -html=coverage.out

# Check coverage by package
go test ./... -coverprofile=coverage.out
go tool cover -func=coverage.out
```

## Best Practices

### 1. Test Naming

Use descriptive test names following this pattern:

```go
func (s *serviceTestSuite) Test<MethodName>_<Scenario>() {
    // Good
    s.T().Log("TestCreateUser_Success")
    s.T().Log("TestCreateUser_DuplicateEmail")
    s.T().Log("TestCreateUser_InvalidInput")

    // Bad
    s.T().Log("TestUser")
    s.T().Log("Test1")
}
```

### 2. Arrange-Act-Assert

Structure tests in three clear sections:

```go
func (s *serviceTestSuite) TestCreateUser_DuplicateEmail() {
    // Arrange - Setup test data and expectations
    req := &model.CreateUserRequest{
        Email: "existing@example.com",
    }
    s.mockRepo.EXPECT().
        GetByEmail(gomock.Any(), req.Email).
        Return(&domain.User{Email: req.Email}, nil)

    // Act - Execute the method under test
    result, err := s.service.CreateUser(context.Background(), req)

    // Assert - Verify the outcome
    s.Error(err)
    s.Nil(result)
    s.Equal(myerrors.ErrEmailAlreadyExists, err)
}
```

### 3. Mock Expectations

Set clear expectations for mock calls:

```go
// Good - Specific expectations
s.mockRepo.EXPECT().
    GetByEmail(gomock.Any(), "test@example.com").
    Return(nil, myerrors.ErrUserNotFound)

s.mockRepo.EXPECT().
    Create(gomock.Any(), gomock.Any()).
    Return(&domain.User{ID: 1}, nil)

// Bad - No expectations (test may pass falsely)
result, _ := s.service.CreateUser(ctx, req)
```

### 4. Test Isolation

Ensure tests don't depend on each other:

```go
func (s *suiteTestSuite) SetupTest() {
    // Fresh database for each test
    s.db = createInMemoryDB()
    s.mockCtrl = gomock.NewController(s.T())
}

func (s *suiteTestSuite) TearDownTest() {
    // Clean up after each test
    s.mockCtrl.Finish()
    s.db.Close()
}
```

### 5. Table-Driven Tests

Use table-driven tests for multiple scenarios:

```go
func (s *validatorTestSuite) TestValidateEmail() {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        {"valid email", "user@example.com", false},
        {"missing @", "userexample.com", true},
        {"missing domain", "user@", true},
        {"empty string", "", true},
    }

    for _, tt := range tests {
        s.Run(tt.name, func() {
            err := s.validator.ValidateEmail(tt.email)
            s.Equal(tt.wantErr, err != nil)
        })
    }
}
```

### 6. Error Testing

Test both error paths and success paths:

```go
func (s *serviceTestSuite) TestGetUser() {
    s.Run("success", func() {
        s.mockRepo.EXPECT().GetByID(gomock.Any(), uint(1)).
            Return(&domain.User{ID: 1}, nil)

        result, err := s.service.GetUser(context.Background(), 1)
        s.NoError(err)
        s.NotNil(result)
    })

    s.Run("not found", func() {
        s.mockRepo.EXPECT().GetByID(gomock.Any(), uint(999)).
            Return(nil, myerrors.ErrUserNotFound)

        result, err := s.service.GetUser(context.Background(), 999)
        s.Error(err)
        s.Nil(result)
    })
}
```

### 7. Context Testing

Test context cancellation and timeouts:

```go
func (s *serviceTestSuite) TestCreateUser_ContextCanceled() {
    ctx, cancel := context.Cancel()
    cancel() // Cancel immediately

    req := &model.CreateUserRequest{
        Email: "test@example.com",
    }

    result, err := s.service.CreateUser(ctx, req)
    s.Error(err)
    s.Nil(result)
}
```

## Common Patterns

### Testing Errors

```go
func (s *serviceTestSuite) TestCreateUser_ValidationError() {
    req := &model.CreateUserRequest{
        Email:    "invalid-email",
        Password: "weak",
    }

    s.mockValidator.EXPECT().
        Validate(req).
        Return(errors.New("validation failed"))

    result, err := s.service.CreateUser(context.Background(), req)

    s.Error(err)
    s.Nil(result)
    s.Contains(err.Error(), "validation")
}
```

### Testing Database Transactions

```go
func (s *repoTestSuite) TestCreateTransaction() {
    s.db.Transaction(func(tx *gorm.DB) error {
        user := &domain.User{Email: "test@example.com"}
        return tx.Create(user).Error
    })

    var count int64
    s.db.Model(&domain.User{}).Count(&count)
    s.Equal(int64(1), count)
}
```

## Troubleshooting

### Common Issues

**Issue**: Mock expectations not met
```bash
FAIL: TestCreateUser (0.00s)
    no matching expected call
```
**Solution**: Verify mock expectations match actual calls

**Issue**: Database lock in tests
```bash
database is locked
```
**Solution**: Use separate in-memory database per test

**Issue**: Flaky tests
```bash
intermittent failures
```
**Solution**: Ensure proper test isolation and cleanup

## Related Documentation

- [Mock Generation](./Mock-Generation.md) - Generating and managing mocks
- [Code Review Guidelines](./Code-Review-Guidelines.md) - Reviewing test code
- [Architecture Overview](../contributors/Architecture-Overview.md) - Understanding test layers

## Additional Resources

- [testify Documentation](https://github.com/stretchr/testify)
- [gomock Documentation](https://github.com/golang/mock)
- [Go Testing Guide](https://golang.org/pkg/testing/)
