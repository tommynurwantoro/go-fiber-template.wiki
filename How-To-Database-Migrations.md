# Database Migrations

> 🟢 **Beginner** | 🎯 **10 minutes**

Learn how to manage database schema changes using migrations in the Go Fiber Template project.

## Overview

This guide covers how to create, run, and manage database migrations using [golang-migrate/migrate](https://github.com/golang-migrate/migrate). Migrations allow you to version-control your database schema and apply changes consistently across different environments.

### What You'll Learn

- What migrations are and why they're important
- How to create new migration files
- How to apply and rollback migrations locally and in Docker
- Best practices for migration management

## Prerequisites

Before working with migrations, ensure you have:

- **Go 1.21+** installed
- **PostgreSQL** running locally or via Docker
- **golang-migrate** CLI tool installed
- **.env file** configured with database credentials

### Installing golang-migrate

```bash
# macOS
brew install golang-migrate

# Linux
curl -L https://github.com/golang-migrate/migrate/releases/download/v4.16.2/migrate.linux-amd64.tar.gz | tar xvz
sudo mv migrate /usr/bin/migrate

# Windows (using scoop)
scoop install migrate
```

Verify installation:
```bash
migrate -version
```

## Understanding Migrations

### What Are Migrations?

Migrations are version-controlled files that describe changes to your database schema over time. Each migration consists of two files:

- **Up migration**: Applies the schema change
- **Down migration**: Reverts the schema change

### Why Use Migrations?

- **Version Control**: Track all schema changes in git
- **Team Collaboration**: Everyone stays in sync
- **Rollback Capability**: Easily undo problematic changes
- **Environment Consistency**: Same changes across dev, staging, production
- **Automation**: Apply changes programmatically

### Migration Structure

```
internal/adapter/database/migrations/
├── 20240929085103_create-table-users.up.sql
├── 20240929085103_create-table-users.down.sql
├── 20240929085107_create-table-tokens.up.sql
└── 20240929085107_create-table-tokens.down.sql
```

Each migration is timestamped (`YYYYMMDDHHMMSS`) to ensure proper ordering.

## Migration Workflow

```mermaid
graph TD
    A[Need Schema Change] --> B[Create Migration Files]
    B --> C[Write Up SQL]
    C --> D[Write Down SQL]
    D --> E[Test Locally]
    E --> F{Test Passed?}
    F -->|No| B
    F -->|Yes| G[Apply Migration]
    G --> H{Working?}
    H -->|No| I[Rollback]
    I --> J[Fix Migration]
    J --> B
    H -->|Yes| K[Commit to Git]
    K --> L[Deploy to Production]
```

## Creating Migrations

### Step 1: Generate Migration Files

Use the Makefile to create new migration files:

```bash
make migration-products
```

This creates two files:
- `20240929120000_create-table-products.up.sql`
- `20240929120000_create-table-products.down.sql`

The timestamp is automatically generated to ensure proper ordering.

### Step 2: Write the Up Migration

Edit the `.up.sql` file to apply your schema changes:

```sql
CREATE TABLE products(
    id              UUID            PRIMARY KEY NOT NULL,
    name            VARCHAR(255)    NOT NULL,
    description     TEXT,
    price           DECIMAL(10,2)   NOT NULL,
    stock           INTEGER         DEFAULT 0 NOT NULL,
    category_id     UUID,
    created_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT fk_category
        FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_name ON products(name);
```

### Step 3: Write the Down Migration

Edit the `.down.sql` file to revert the changes:

```sql
DROP INDEX IF EXISTS idx_products_name;
DROP INDEX IF EXISTS idx_products_category;
DROP TABLE IF EXISTS products;
```

### Key Points

- **Use UUID** for primary keys (project standard)
- **Include timestamps** (`created_at`, `updated_at`) on all tables
- **Add foreign key constraints** for relationships
- **Create indexes** on frequently queried columns
- **Drop in reverse order** (indexes before tables)

### Existing Migration Examples

**Users Table:**
```sql
CREATE TABLE users(
    id              UUID            PRIMARY KEY NOT NULL,
    name            VARCHAR(255)    NOT NULL,
    email           VARCHAR(255)    NOT NULL UNIQUE,
    password        VARCHAR(255)    NOT NULL,
    role            VARCHAR(255)    NOT NULL,
    verified_email  BOOLEAN         DEFAULT FALSE NOT NULL,
    created_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```

**Tokens Table (with Foreign Key):**
```sql
CREATE TABLE tokens(
    id              UUID            PRIMARY KEY NOT NULL,
    token           VARCHAR(255)    NOT NULL,
    user_id         UUID            NOT NULL,
    type            VARCHAR(255)    NOT NULL,
    expires         TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL,
    created_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT fk_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

## Running Migrations

### Local Development

#### Apply All Pending Migrations

```bash
make migrate-up
```

This connects to your local PostgreSQL (using credentials from `.env`) and applies all unapplied migrations.

#### Rollback Last Migration

```bash
make migrate-down
```

This reverts the most recently applied migration.

### Docker Environment

When running the application with Docker Compose:

#### Apply Migrations in Docker

```bash
# Start containers first
make docker

# In another terminal, apply migrations
make migrate-docker-up
```

The Docker command runs the migration tool within the Docker network, ensuring it can reach the database container.

#### Rollback Migrations in Docker

```bash
make migrate-docker-down
```

This rolls back all migrations (uses `-all` flag).

### What Happens During Migration

1. **Migration tool reads** all migration files
2. **Creates `schema_migrations` table** if it doesn't exist
3. **Checks version** to find applied migrations
4. **Executes up files** for unapplied migrations in order
5. **Updates version** in `schema_migrations` table

## Rolling Back Migrations

### Single Rollback

Rollback the most recent migration:

```bash
# Local
make migrate-down

# Docker
make migrate-docker-down
```

### Multiple Rollbacks

To rollback multiple migrations, run the command multiple times or use the golang-migrate CLI directly:

```bash
# Rollback 3 migrations
migrate -database "postgres://user:pass@localhost:5432/dbname?sslmode=disable" \
  -path internal/adapter/database/migrations down 3
```

### Complete Rollback

To rollback all migrations:

```bash
# Docker (uses -all flag)
make migrate-docker-down

# Local
migrate -database "postgres://user:pass@localhost:5432/dbname?sslmode=disable" \
  -path internal/adapter/database/migrations down 999
```

## Best Practices

### 1. **Make Migrations Reversible**

Always write both up and down migrations. Test both directions:

```bash
# Apply
make migrate-up

# Verify
psql -d your_database -c "\dt"

# Rollback
make migrate-down

# Verify
psql -d your_database -c "\dt"
```

### 2. **Keep Migrations Small and Focused**

Each migration should do one thing:
- ✅ `create-table-users`
- ✅ `add-index-on-email`
- ❌ `create-tables-and-seed-data`

### 3. **Avoid Data Modifications in Migrations**

Migrations should only modify schema, not data:
- ✅ `CREATE TABLE`, `ALTER TABLE`, `CREATE INDEX`
- ❌ `INSERT`, `UPDATE`, `DELETE` (use seed scripts instead)

### 4. **Test Before Committing**

```bash
# Test up migration
make migrate-up

# Test down migration
make migrate-down

# Test up again
make migrate-up
```

### 5. **Use Transactions**

Wrap complex migrations in transactions:

```sql
BEGIN;

CREATE TABLE categories(
    id UUID PRIMARY KEY NOT NULL,
    name VARCHAR(255) NOT NULL
);

CREATE INDEX idx_categories_name ON categories(name);

COMMIT;
```

### 6. **Handle Breaking Changes Carefully**

When changing existing schema:
1. Create new column/table
2. Deploy code that uses both old and new
3. Migrate data
4. Deploy code that uses only new
5. Remove old column/table

### 7. **Never Modify Existing Migrations**

Once committed, never change a migration file. Instead:
- Create a new migration to fix the issue
- If in development only, you can rollback and recreate

### 8. **Use Descriptive Names**

```
✅ 20240929120000_create-table-products.up.sql
✅ 20240929120001_add-index-on-user-email.up.sql
❌ 20240929120002_migration.up.sql
```

### 9. **Backup Before Production**

Always backup before running migrations in production:

```bash
pg_dump dbname > backup_before_migration.sql
make migrate-up
```

### 10. **Review Foreign Key Constraints**

Use appropriate actions:
- `ON DELETE CASCADE`: Delete related records
- `ON DELETE SET NULL`: Set FK to NULL
- `ON DELETE RESTRICT`: Prevent deletion (default)

## Common Issues

### Issue 1: Migration Tool Not Found

**Error:** `bash: migrate: command not found`

**Solution:** Install golang-migrate CLI (see Prerequisites section)

### Issue 2: Database Connection Failed

**Error:** `error: connection refused` or `error: database "dbname" does not exist`

**Solution:**
```bash
# Check PostgreSQL is running
psql -U postgres -h localhost

# Verify .env file has correct credentials
cat .env | grep DATABASE

# Create database if needed
psql -U postgres -c "CREATE DATABASE your_database;"
```

### Issue 3: Migration "Dirty" State

**Error:** `Dirty database version ... Fix and force version`

**Solution:**
```bash
# Fix the migration file, then force version
migrate -database "postgres://..." -path internal/adapter/database/migrations force <version>
```

### Issue 4: Foreign Key Constraint Fails

**Error:** `constraint "fk_name" does not exist`

**Solution:**
1. Drop migration if not applied
2. Verify referenced table exists
3. Check foreign key name matches in up and down migrations
4. Re-apply migration

### Issue 5: Docker Network Issues

**Error:** `Cannot connect to database` when using `make migrate-docker-up`

**Solution:**
```bash
# Verify Docker network exists
docker network ls | grep go-fiber-template

# Ensure database container is running
docker ps | grep postgres

# Check container can be reached
docker run --rm --network go-fiber-template_go-network \
  postgres:15 psql "postgres://user:pass@host:5432/dbname" -c "SELECT 1;"
```

### Issue 6: Timestamp Conflicts

**Error:** Two migrations have same timestamp

**Solution:**
1. Rename one migration with later timestamp
2. Or delete and recreate migration

### Issue 7: Rollback Fails Due to Data

**Error:** `Cannot drop table because other objects depend on it`

**Solution:**
Ensure down migration drops objects in correct order:
```sql
-- Drop indexes first
DROP INDEX IF EXISTS idx_products_name;
DROP INDEX IF EXISTS idx_products_category;

-- Then drop table
DROP TABLE IF EXISTS products;
```

## Migration File Reference

### Makefile Commands

| Command | Description |
|---------|-------------|
| `make migration-<table>` | Create new migration files |
| `make migrate-up` | Apply migrations (local) |
| `make migrate-down` | Rollback last migration (local) |
| `make migrate-docker-up` | Apply migrations (Docker) |
| `make migrate-docker-down` | Rollback migrations (Docker) |

### Migration File Paths

```
internal/adapter/database/migrations/
├── YYYYMMDDHHMMSS_create-table-<name>.up.sql
└── YYYYMMDDHHMMSS_create-table-<name>.down.sql
```

### Environment Variables

From `.env`:
```bash
DATABASE_HOST=localhost      # or 'postgres' in Docker
DATABASE_USER=your_user
DATABASE_PASSWORD=your_password
DATABASE_NAME=your_database
```

## See Also

- [Configuration Guide](../Configuration-Guide.md) - Database setup and configuration
- [Quick Start](../Quick-Start.md) - Initial project setup
- [golang-migrate Documentation](https://github.com/golang-migrate/migrate)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
