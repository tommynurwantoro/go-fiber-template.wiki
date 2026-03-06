# Code Review Guidelines

> 🟢 **Beginner** | **10 minutes**

> A comprehensive guide to conducting effective code reviews in the go-fiber-template project.

## Overview

Code reviews are essential for maintaining code quality, sharing knowledge, and ensuring consistency across the codebase. This guide outlines best practices for both reviewers and contributors.

## Review Process

### Before Reviewing

1. **Check the PR description**
   - Does it clearly explain what changes were made and why?
   - Are there any breaking changes or migration steps?
   - Is the issue/ticket reference included?

2. **Review the changes**
   - Click the "Files changed" tab
   - Review changes in chronological order (oldest to newest)
   - Look at the full context, not just diffs

3. **Test the changes** (if applicable)
   - Check out the branch locally
   - Run the application
   - Test the affected functionality

## Review Checklist

### Functionality

- [ ] Does the code implement the requirements?
- [ ] Are all edge cases handled?
- [ ] Is error handling appropriate?
- [ ] Are there any potential race conditions?
- [ ] Does the code follow the architecture patterns?

### Code Quality

- [ ] Is the code readable and understandable?
- [ ] Are variable and function names descriptive?
- [ ] Is the code appropriately commented?
- [ ] Are there any obvious optimizations?
- [ ] Is the code DRY (Don't Repeat Yourself)?

### Testing

- [ ] Are there unit tests for new functionality?
- [ ] Do existing tests still pass?
- [ ] Is test coverage adequate?
- [ ] Are tests well-structured and maintainable?
- [ ] Do tests cover edge cases?

### Documentation

- [ ] Is the code documented with comments?
- [ ] Are public functions documented?
- [ ] Are complex algorithms explained?
- [ ] Is the README updated (if needed)?
- [ ] Are API docs updated (Swagger)?

### Security

- [ ] Are user inputs properly validated?
- [ ] Are sensitive data properly handled?
- [ ] Are authentication/authorization checks in place?
- [ ] Are there any SQL injection risks?
- [ ] Are dependencies up to date?

### Performance

- [ ] Are database queries optimized?
- [ ] Are there any N+1 query problems?
- [ ] Is caching used appropriately?
- [ ] Are there any memory leaks?
- [ ] Is goroutine usage correct?

## What to Look For

### 1. Go Best Practices

**Good:**
```go
// Early returns reduce nesting
func (s *UserService) GetUser(id uint) (*User, error) {
    user, err := s.repo.GetByID(id)
    if err != nil {
        return nil, err
    }

    return user, nil
}
```

**Needs Improvement:**
```go
// Deep nesting makes code harder to read
func (s *UserService) GetUser(id uint) (*User, error) {
    user, err := s.repo.GetByID(id)
    if err == nil {
        return user, nil
    } else {
        return nil, err
    }
}
```

### 2. Error Handling

**Good:**
```go
// Wrap errors with context
if err := s.repo.Create(user); err != nil {
    return fmt.Errorf("failed to create user: %w", err)
}
```

**Needs Improvement:**
```go
// Swallowing errors
if err := s.repo.Create(user); err != nil {
    log.Println(err)
    return nil
}
```

### 3. Repository Pattern

**Good:**
```go
// Using repository interface
type UserService struct {
    repo repository.UserRepository
}
```

**Needs Improvement:**
```go
// Direct database access
type UserService struct {
    db *gorm.DB
}
```

### 4. Context Usage

**Good:**
```go
// Passing context through layers
func (s *Service) CreateUser(ctx context.Context, req *Request) (*User, error) {
    return s.repo.Create(ctx, user)
}
```

**Needs Improvement:**
```go
// Not using context
func (s *Service) CreateUser(req *Request) (*User, error) {
    return s.repo.Create(user)
}
```

### 5. Validation

**Good:**
```go
// Struct validation with tags
type CreateUserRequest struct {
    Email    string `json:"email" validate:"required,email"`
    Password string `json:"password" validate:"required,min=8"`
}
```

**Needs Improvement:**
```go
// Manual validation scattered in code
func (s *Service) CreateUser(req *Request) error {
    if req.Email == "" {
        return errors.New("email is required")
    }
    // ... more manual validation
}
```

## Giving Feedback

### Be Constructive

**Good:**
```
I noticed this function is getting quite long. Would you consider
extracting the validation logic into a separate helper function?
This would make the code easier to test and reuse.

For example:
```go
func validateUserRequest(req *CreateUserRequest) error {
    // validation logic
}
```
```

**Needs Improvement:**
```
This function is too long. Refactor it.
```

### Provide Examples

When suggesting changes, provide concrete examples:

**Good:**
```
Instead of using a loop to check permissions, we could use a map for O(1) lookups:

```go
// Before
for _, role := range user.Roles {
    if role == "admin" {
        return true
    }
}

// After
if hasPermission(user.Roles, "admin") {
    return true
}
```
```

### Explain Why

Don't just say what's wrong - explain the impact:

**Good:**
```
This database query is called in a loop, which could lead to N+1 query
performance issues. Consider fetching all records in a single query and
filtering in memory, or using a JOIN.
```

**Needs Improvement:**
```
Don't query in a loop.
```

### Ask Questions

Sometimes it's better to ask for clarification:

```
I notice we're storing passwords in plain text here. Is there a
reason we're not using the crypto package for hashing?

If this is intentional for testing, let's add a comment explaining that.
```

## Common Review Scenarios

### 1. Missing Tests

```
Thanks for adding this new feature! Could you also add some unit tests
to cover the edge cases? Here are some scenarios to consider:
- What happens if the user doesn't exist?
- What happens with invalid input?
- What happens on database errors?

Take a look at the Testing Strategy guide for examples.
```

### 2. Breaking Changes

```
I notice this changes the API response format. This is a breaking change
that could affect existing clients. Can we:

1. Version the new endpoint (e.g., /api/v2/users)
2. Or maintain backward compatibility by adding the new field
   alongside the existing one?

Let's discuss which approach makes more sense here.
```

### 3. Performance Concerns

```
I'm concerned about the performance of this query when the table grows.
Have you considered adding an index on the `email` column?

Also, we're fetching all users into memory. Could we add pagination
or use a cursor for large result sets?
```

### 4. Security Issues

```
This looks like a potential SQL injection vulnerability. We're
concatenating user input directly into the query string.

Instead, let's use parameterized queries:

```go
// Before
query := fmt.Sprintf("SELECT * FROM users WHERE name = '%s'", name)

// After
query := "SELECT * FROM users WHERE name = ?"
db.Query(query, name)
```

This is a security issue that should be fixed before merging.
```

## Approval Criteria

A PR should be approved when:

1. ✅ All review comments are addressed or discussed
2. ✅ All tests pass locally and in CI
3. ✅ Code follows project conventions
4. ✅ Documentation is updated
5. ✅ No critical issues remain
6. ✅ At least one approval from a maintainer

## For Contributors

### Before Requesting Review

1. **Self-review** your changes first
2. **Run all tests** locally
3. **Check for obvious issues** (typos, formatting)
4. **Update documentation** if needed
5. **Write a clear PR description**

### Responding to Feedback

**Do:**
- Address each comment individually
- Ask for clarification if needed
- Explain your reasoning if you disagree
- Update your PR promptly

**Don't:**
- Ignore feedback
- Take comments personally
- Push back without explanation
- Let PRs go stale

### Handling Rejection

If your PR is rejected:

1. **Understand why** - Read the review carefully
2. **Ask questions** - If anything is unclear
3. **Make changes** - Address the feedback
4. **Re-request review** - When ready

## Review Etiquette

### For Reviewers

- Be respectful and constructive
- Assume good intentions
- Focus on the code, not the person
- Respond in a timely manner
- Recognize good work

### For Contributors

- Be open to feedback
- Don't take criticism personally
- Ask questions to learn
- Thank reviewers for their time
- Learn from the process

## Quick Reference

### Common Review Comments

| Category | Example |
|----------|---------|
| **Clarity** | "Can you add a comment explaining this logic?" |
| **Performance** | "This query could be optimized with an index" |
| **Security** | "Let's use parameterized queries here" |
| **Testing** | "Could you add a test for the error case?" |
| **Style** | "Let's follow the naming convention in the rest of the file" |
| **Documentation** | "Can you update the README with this new feature?" |

### Approval Workflow

```
1. Review PR → 2. Request Changes → 3. Contributor Updates →
4. Re-request Review → 5. Approve → 6. Merge
```

## Related Documentation

- [Pull Request Workflow](./Pull-Request-Workflow.md) - Creating and managing PRs
- [Testing Strategy](./Testing-Strategy.md) - Writing tests for review
- [Architecture Overview](./Architecture-Overview.md) - Understanding codebase structure

## Additional Resources

- [Effective Code Review](https://google.github.io/eng-practices/review/)
- [Code Review Best Practices](https://github.com/thoughtbot/guides/tree/master/code-review)
- [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)
