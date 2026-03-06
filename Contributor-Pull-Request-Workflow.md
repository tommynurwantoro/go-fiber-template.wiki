# Pull Request Workflow

> 🟢 **Beginner** | **10 minutes**

> A complete guide to creating, managing, and merging pull requests in the go-fiber-template project.

## Overview

Pull requests (PRs) are the primary way to contribute changes to this project. This guide covers the entire workflow from branching to merging.

## Branch Naming

### Naming Convention

Use descriptive branch names following this pattern:

```
<type>/<short-description>
```

### Branch Types

| Type | Example | Usage |
|------|---------|-------|
| `feature` | `feature/user-authentication` | New functionality |
| `fix` | `fix/login-bug` | Bug fixes |
| `refactor` | `refactor/user-service` | Code refactoring |
| `docs` | `docs/api-endpoints` | Documentation changes |
| `test` | `test/user-repository` | Test additions or updates |
| `chore` | `chore/update-dependencies` | Maintenance tasks |

### Good Examples

```
✅ feature/oauth-google-integration
✅ fix/password-validation-error
✅ refactor/repository-pattern
✅ docs/contributing-guide
✅ test/user-service-coverage
```

### Bad Examples

```
❌ stuff
❌ fix
❌ new-branch
❌ user-stuff-and-things
❌ tmp
```

## Creating a Pull Request

### 1. Update Your Branch

Before creating a PR, ensure your branch is up to date:

```bash
# Fetch latest changes
git fetch origin

# Rebase your branch on main
git rebase origin/main

# Or merge main into your branch
git merge origin/main
```

### 2. Run Tests

Ensure all tests pass:

```bash
# Run all tests
make tests

# Run linter
make lint

# Run with coverage
make testsum
```

### 3. Commit Your Changes

Ensure your commits follow best practices:

```bash
# Stage your changes
git add .

# Commit with a clear message
git commit -m "feat: add Google OAuth integration

- Implement OAuth2 flow with Google
- Add user profile sync
- Update authentication middleware

Closes #123"
```

### 4. Push Your Branch

```bash
# Push to origin
git push origin feature/oauth-google-integration
```

### 5. Create the PR

Using GitHub CLI:

```bash
# Create PR with template
gh pr create --template .github/pull_request_template.md
```

Or via GitHub web interface:
1. Navigate to the repository
2. Click "Pull requests"
3. Click "New pull request"
4. Select your branch
5. Fill in the PR template
6. Click "Create pull request"

## PR Description Template

Use this template for your PR descriptions:

```markdown
## Description
Brief description of what this PR does and why it's needed.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (improving code structure without changing functionality)
- [ ] Test addition or update

## Related Issue
Fixes #123
Related to #456

## Changes Made
- List of major changes
- Include database migrations if any
- Include configuration changes if any
- Include breaking changes if any

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed
- [ ] All tests passing locally

## Screenshots (if applicable)
[Add screenshots for UI changes]

## Checklist
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published

## Additional Notes
[Any additional information for reviewers]
```

## Review Process

### 1. Automated Checks

Your PR will automatically run:
- **Tests** - All unit and integration tests
- **Linting** - golangci-lint checks
- **Build** - Verify the code compiles
- **Security** - Dependency vulnerability scan

### 2. Code Review

At least one maintainer must review your PR:
- They will check the code quality and design
- They may request changes or ask questions
- They will ensure tests are adequate
- They will verify documentation is updated

### 3. Addressing Feedback

When you receive review comments:

```bash
# Make changes locally
git checkout your-branch
# Make your changes
git add .
git commit -m "Address review feedback"

# Push updates
git push origin your-branch
```

### 4. Approval

Once all feedback is addressed:
- At least one maintainer must approve
- All automated checks must pass
- No unresolved conversations

## Merging Guidelines

### When to Merge

A PR is ready to merge when:
- ✅ All automated checks pass
- ✅ At least one approval from a maintainer
- ✅ All review comments addressed
- ✅ Documentation updated
- ✅ Tests added/updated
- ✅ No merge conflicts

### Merge Methods

**Squash and Merge** (Preferred for most PRs):
```
Combines all commits into a single commit
Cleaner git history
```

**Merge Commit** (For preserving history):
```
Preserves all commits
Useful for feature branches with multiple meaningful commits
```

**Rebase and Merge** (Rarely used):
```
Replays commits on main
Use only for very linear history
```

### Before Merging

1. **Update your branch** one last time:
   ```bash
   git fetch origin
   git rebase origin/main
   ```

2. **Resolve any conflicts**:
   ```bash
   # Fix conflicts
   git add .
   git rebase --continue
   ```

3. **Run tests one final time**:
   ```bash
   make tests
   make lint
   ```

## Post-Merge

### After Your PR is Merged

1. **Delete your branch** (if desired):
   ```bash
   git branch -d feature/your-feature
   git push origin --delete feature/your-feature
   ```

2. **Update your local main**:
   ```bash
   git checkout main
   git pull origin main
   ```

3. **Celebrate!** 🎉

### Notify Team

For significant changes:
- Update the team in the appropriate channel
- Document breaking changes
- Update relevant documentation

## Troubleshooting

### Merge Conflicts

```bash
# Fetch latest changes
git fetch origin

# Rebase on main
git rebase origin/main

# Fix conflicts in your editor
# Mark files as resolved
git add <resolved-files>

# Continue rebase
git rebase --continue

# Push updated branch
git push origin feature/your-feature --force-with-lease
```

### Failing Tests

1. **Run tests locally**:
   ```bash
   make tests
   ```

2. **Check specific test**:
   ```bash
   go test -v ./internal/application/service -run TestUserService
   ```

3. **Fix issues and commit**:
   ```bash
   git add .
   git commit -m "fix: resolve test failures"
   git push
   ```

### Linting Errors

```bash
# Run linter
make lint

# Auto-fix where possible
golangci-lint run --fix

# Manual fixes for remaining issues
git add .
git commit -m "fix: resolve linting issues"
git push
```

## Best Practices

### 1. Keep PRs Focused

```
✅ Good: One feature or fix per PR
❌ Bad: Multiple unrelated changes in one PR
```

### 2. Keep PRs Small

```
✅ Good: < 400 lines changed
✅ Acceptable: 400-800 lines
❌ Bad: > 800 lines (consider splitting)
```

### 3. Write Clear Commit Messages

```
✅ Good: "feat: add OAuth2 Google authentication"
❌ Bad: "update", "fix stuff", "wip"
```

### 4. Respond Promptly

- Address review feedback within 48 hours
- Keep the PR moving forward
- Communicate if you need more time

### 5. Update Documentation

- Update README for user-facing changes
- Update API docs for endpoint changes
- Update comments for code changes

## Quick Reference

### Essential Commands

```bash
# Create branch
git checkout -b feature/your-feature

# Make changes and commit
git add .
git commit -m "feat: add feature"

# Push to remote
git push origin feature/your-feature

# Update with latest main
git fetch origin
git rebase origin/main

# Create PR (GitHub CLI)
gh pr create

# Check PR status
gh pr status

# View PR checks
gh pr checks
```

### PR Lifecycle

```
1. Create Branch → 2. Develop & Test → 3. Create PR →
4. Automated Checks → 5. Code Review → 6. Address Feedback →
7. Approval → 8. Merge → 9. Delete Branch
```

## Related Documentation

- [Code Review Guidelines](./Code-Review-Guidelines.md) - Conducting reviews
- [Testing Strategy](./Testing-Strategy.md) - Writing tests for PRs
- [Contributing Guide](../Contributing-Guide.md) - General contribution guidelines

## Additional Resources

- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [About Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [gh CLI Documentation](https://cli.github.com/manual/)
