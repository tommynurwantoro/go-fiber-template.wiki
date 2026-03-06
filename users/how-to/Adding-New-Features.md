# Adding New Features

> [!TIP]
> **Level:** 🟡 Intermediate | **Time:** 20 minutes

Learn the complete workflow for adding new features to the Go Fiber Template.

## Overview

This guide walks through adding a **Product** feature with full CRUD operations, demonstrating the layered architecture from domain to API.

## Feature: Product Management

We'll build:
- Product entity (name, price, description)
- Repository interface and implementation
- Service layer with business logic
- HTTP handlers for CRUD
- Routes with authentication
- Tests
- Swagger documentation

## Step 1: Create Domain Entity

**File:** `internal/domain/product.go`

```go
package domain

import (
	"time"

	"github.com/google/uuid"
)

type Product struct {
	ID          uuid.UUID `gorm:"primaryKey;not null" json:"id"`
	Name        string    `gorm:"not null" json:"name" validate:"required,min=3,max=100"`
	Price       float64   `gorm:"not null" json:"price" validate:"required,gt=0"`
	Description string    `json:"description"`
	CreatedAt   time.Time `gorm:"autoCreateTime:milli" json:"created_at"`
	UpdatedAt   time.Time `gorm:"autoCreateTime:milli;autoUpdateTime:milli" json:"updated_at"`
}
```

**Commit:**
```bash
git add internal/domain/product.go
git commit -m "feat: add Product domain entity"
```

## Step 2: Create Domain Errors

**File:** `internal/domain/myerrors/product.go`

```go
package myerrors

import "errors"

var (
	ErrProductNotFound       = errors.New("product not found")
	ErrGetProductFailed      = errors.New("failed to get product")
	ErrCreateProductFailed   = errors.New("failed to create product")
	ErrUpdateProductFailed   = errors.New("failed to update product")
	ErrDeleteProductFailed   = errors.New("failed to delete product")
)
```

**Commit:**
```bash
git add internal/domain/myerrors/product.go
git commit -m "feat: add Product domain errors"
```

## Step 3: Create Repository Interface

**File:** `internal/domain/repository/product_repository.go`

```go
package repository

import (
	"context"
	"app/internal/domain"
)

type ProductRepository interface {
	Create(ctx context.Context, product *domain.Product) (*domain.Product, error)
	GetByID(ctx context.Context, id string) (*domain.Product, error)
	Update(ctx context.Context, product *domain.Product) (*domain.Product, error)
	Delete(ctx context.Context, id string) error
	List(ctx context.Context, limit, offset int) ([]domain.Product, int64, error)
}
```

**Commit:**
```bash
git add internal/domain/repository/product_repository.go
git commit -m "feat: add ProductRepository interface"
```

## Step 4: Create Repository Implementation

**File:** `internal/adapter/database/repository/product_repository.go`

```go
package repository

import (
	"app/internal/adapter/database"
	"app/internal/domain"
	"app/internal/domain/myerrors"
	"context"
	"errors"

	"github.com/google/uuid"
	"github.com/tommynurwantoro/golog"
	"gorm.io/gorm"
)

type ProductRepositoryImpl struct {
	DB database.DatabaseAdapter `inject:"database"`
}

func (r *ProductRepositoryImpl) Create(ctx context.Context, product *domain.Product) (*domain.Product, error) {
	product.ID = uuid.Must(uuid.NewV7())
	result := r.DB.GetDB().WithContext(ctx).Create(product)
	if result.Error != nil {
		golog.Error("Error creating product", result.Error)
		return nil, myerrors.ErrCreateProductFailed
	}
	return product, nil
}

func (r *ProductRepositoryImpl) GetByID(ctx context.Context, id string) (*domain.Product, error) {
	var product domain.Product
	result := r.DB.GetDB().WithContext(ctx).First(&product, "id = ?", id)
	if result.Error != nil {
		if errors.Is(result.Error, gorm.ErrRecordNotFound) {
			return nil, myerrors.ErrProductNotFound
		}
		golog.Error("Error getting product by id", result.Error)
		return nil, myerrors.ErrGetProductFailed
	}
	return &product, nil
}

func (r *ProductRepositoryImpl) Update(ctx context.Context, product *domain.Product) (*domain.Product, error) {
	result := r.DB.GetDB().WithContext(ctx).Where("id = ?", product.ID).Updates(product)

	if result.RowsAffected == 0 {
		return nil, myerrors.ErrProductNotFound
	}

	if result.Error != nil {
		golog.Error("Error updating product", result.Error)
		return nil, myerrors.ErrUpdateProductFailed
	}
	return product, nil
}

func (r *ProductRepositoryImpl) Delete(ctx context.Context, id string) error {
	result := r.DB.GetDB().WithContext(ctx).Delete(&domain.Product{}, "id = ?", id)

	if result.RowsAffected == 0 {
		return myerrors.ErrProductNotFound
	}

	if result.Error != nil {
		golog.Error("Error deleting product", result.Error)
		return myerrors.ErrDeleteProductFailed
	}
	return nil
}

func (r *ProductRepositoryImpl) List(ctx context.Context, limit, offset int) ([]domain.Product, int64, error) {
	var products []domain.Product
	var totalResults int64

	query := r.DB.GetDB().WithContext(ctx).Order("created_at asc")

	resultCount := query.Find(&products).Count(&totalResults)
	if resultCount.Error != nil {
		golog.Error("Error counting products", resultCount.Error)
		return nil, 0, myerrors.ErrGetProductFailed
	}

	result := query.Limit(limit).Offset(offset).Find(&products)
	if result.Error != nil {
		golog.Error("Error getting products", result.Error)
		return nil, 0, myerrors.ErrGetProductFailed
	}

	return products, totalResults, nil
}
```

**Register in Bootstrap:**

File: `internal/bootstrap/adapter.go` - Add to `RegisterAdapters()`:

```go
func RegisterAdapters() {
	appContainer.RegisterService("productRepository", new(repository.ProductRepositoryImpl))
}
```

**Commit:**
```bash
git add internal/adapter/database/repository/product_repository.go
git add internal/bootstrap/adapter.go
git commit -m "feat: add ProductRepository implementation"
```

## Step 5: Create Service

**File:** `internal/application/service/product_service.go`

```go
package service

import (
	"app/internal/application/model"
	"app/internal/domain"
	"app/internal/domain/myerrors"
	"app/internal/domain/repository"
	"app/internal/pkg/validator"
	"context"

	"github.com/google/uuid"
	"github.com/tommynurwantoro/golog"
)

//go:generate mockgen -source=product_service.go -destination=mocks/product_service.go -package=mocks

type ProductService interface {
	CreateProduct(ctx context.Context, req *model.CreateProductRequest) (*domain.Product, error)
	GetProduct(ctx context.Context, id string) (*domain.Product, error)
	UpdateProduct(ctx context.Context, id string, req *model.UpdateProductRequest) (*domain.Product, error)
	DeleteProduct(ctx context.Context, id string) error
	ListProducts(ctx context.Context, req *model.ListProductsRequest) ([]domain.Product, int64, error)
}

type ProductServiceImpl struct {
	ProductRepository repository.ProductRepository `inject:"productRepository"`
	Validator         validator.Validator          `inject:"validator"`
}

func (s *ProductServiceImpl) CreateProduct(ctx context.Context, req *model.CreateProductRequest) (*domain.Product, error) {
	if err := s.Validator.Validate(ctx, req); err != nil {
		golog.Error("Error validating create product request", err)
		return nil, myerrors.ErrInvalidRequest
	}

	product := &domain.Product{
		Name:        req.Name,
		Price:       req.Price,
		Description: req.Description,
	}

	newProduct, err := s.ProductRepository.Create(ctx, product)
	if err != nil {
		return nil, err
	}

	return newProduct, nil
}

func (s *ProductServiceImpl) GetProduct(ctx context.Context, id string) (*domain.Product, error) {
	if _, err := uuid.Parse(id); err != nil {
		return nil, myerrors.ErrInvalidRequest
	}

	product, err := s.ProductRepository.GetByID(ctx, id)
	if err != nil {
		return nil, err
	}

	return product, nil
}

func (s *ProductServiceImpl) UpdateProduct(ctx context.Context, id string, req *model.UpdateProductRequest) (*domain.Product, error) {
	if err := s.Validator.Validate(ctx, req); err != nil {
		golog.Error("Error validating update product request", err)
		return nil, myerrors.ErrInvalidRequest
	}

	if req.Name == nil && req.Price == nil && req.Description == nil {
		return nil, myerrors.ErrInvalidRequest
	}

	product, err := s.ProductRepository.GetByID(ctx, id)
	if err != nil {
		return nil, err
	}

	if req.Name != nil {
		product.Name = *req.Name
	}
	if req.Price != nil {
		product.Price = *req.Price
	}
	if req.Description != nil {
		product.Description = *req.Description
	}

	updatedProduct, err := s.ProductRepository.Update(ctx, product)
	if err != nil {
		return nil, err
	}

	return updatedProduct, nil
}

func (s *ProductServiceImpl) DeleteProduct(ctx context.Context, id string) error {
	if _, err := uuid.Parse(id); err != nil {
		return myerrors.ErrInvalidRequest
	}

	err := s.ProductRepository.Delete(ctx, id)
	if err != nil {
		return err
	}

	return nil
}

func (s *ProductServiceImpl) ListProducts(ctx context.Context, req *model.ListProductsRequest) ([]domain.Product, int64, error) {
	if err := s.Validator.Validate(ctx, req); err != nil {
		golog.Error("Error validating list products request", err)
		return nil, 0, myerrors.ErrInvalidRequest
	}

	offset := (req.Page - 1) * req.Limit
	products, totalResults, err := s.ProductRepository.List(ctx, req.Limit, offset)
	if err != nil {
		return nil, 0, err
	}

	return products, totalResults, nil
}
```

**Register in Bootstrap:**

File: `internal/bootstrap/application.go` - Add to `RegisterServices()`:

```go
func RegisterServices() {
	// ... existing code ...
	appContainer.RegisterService("productService", new(service.ProductServiceImpl))
}
```

**Commit:**
```bash
git add internal/application/service/product_service.go
git add internal/bootstrap/application.go
git commit -m "feat: add ProductService"
```

## Step 6: Create Request/Response Models

**File:** `internal/application/model/product.go`

```go
package model

type CreateProductRequest struct {
	Name        string  `json:"name" validate:"required,min=3,max=100"`
	Price       float64 `json:"price" validate:"required,gt=0"`
	Description string  `json:"description"`
}

type UpdateProductRequest struct {
	Name        *string  `json:"name" validate:"omitempty,min=3,max=100"`
	Price       *float64 `json:"price" validate:"omitempty,gt=0"`
	Description *string  `json:"description"`
}

type ListProductsRequest struct {
	Page  int `json:"page" validate:"min=1"`
	Limit int `json:"limit" validate:"min=1,max=100"`
}

type ProductResponse struct {
	ID          string  `json:"id"`
	Name        string  `json:"name"`
	Price       float64 `json:"price"`
	Description string  `json:"description"`
	CreatedAt   string  `json:"created_at"`
	UpdatedAt   string  `json:"updated_at"`
}
```

**Commit:**
```bash
git add internal/application/model/product.go
git commit -m "feat: add Product request/response models"
```

## Step 7: Create Handler

**File:** `internal/application/handler/product_handler.go`

```go
package handler

import (
	"app/internal/application/model"
	"app/internal/application/service"
	"app/internal/pkg/formatter"
	"math"

	"github.com/gofiber/fiber/v2"
	"github.com/google/uuid"
	"github.com/tommynurwantoro/golog"
)

type ProductHandler interface {
	CreateProduct(c *fiber.Ctx) error
	GetProduct(c *fiber.Ctx) error
	UpdateProduct(c *fiber.Ctx) error
	DeleteProduct(c *fiber.Ctx) error
	ListProducts(c *fiber.Ctx) error
}

type ProductHandlerImpl struct {
	ProductService service.ProductService `inject:"productService"`
}

// @Tags         Products
// @Summary      Create a product
// @Description  Create a new product with validation
// @Security     BearerAuth
// @Accept       json
// @Produce      json
// @Param        request  body      model.CreateProductRequest  true  "Product data"
// @Success      201      {object}  formatter.SuccessResponse{data=model.ProductResponse}
// @Failure      400      {object}  model.ErrorInvalidRequest
// @Failure      401      {object}  model.ErrorUnauthorized
// @Failure      403      {object}  model.ErrorForbidden
// @Router       /v1/products [post]
func (h *ProductHandlerImpl) CreateProduct(c *fiber.Ctx) error {
	var req model.CreateProductRequest
	if err := c.BodyParser(&req); err != nil {
		golog.Error("Error parsing request body", err)
		return fiber.NewError(fiber.StatusBadRequest, "Invalid request body")
	}

	product, err := h.ProductService.CreateProduct(c.Context(), &req)
	if err != nil {
		return err
	}

	resp := &model.ProductResponse{
		ID:          product.ID.String(),
		Name:        product.Name,
		Price:       product.Price,
		Description: product.Description,
		CreatedAt:   product.CreatedAt.Format("2006-01-02T15:04:05Z07:00"),
		UpdatedAt:   product.UpdatedAt.Format("2006-01-02T15:04:05Z07:00"),
	}

	return c.Status(fiber.StatusCreated).
		JSON(formatter.NewSuccessResponse(formatter.Success, "Product created successfully", resp))
}

// @Tags         Products
// @Summary      Get a product
// @Description  Get a single product by its ID
// @Security     BearerAuth
// @Accept       json
// @Produce      json
// @Param        productId  path      string  true  "Product UUID"
// @Success      200        {object}  model.ProductResponse
// @Failure      400        {object}  model.ErrorInvalidRequest
// @Failure      401        {object}  model.ErrorUnauthorized
// @Failure      404        {object}  model.ErrorNotFound
// @Router       /v1/products/{productId} [get]
func (h *ProductHandlerImpl) GetProduct(c *fiber.Ctx) error {
	productID := c.Params("productId")

	if _, err := uuid.Parse(productID); err != nil {
		return fiber.NewError(fiber.StatusBadRequest, "Invalid product ID")
	}

	product, err := h.ProductService.GetProduct(c.Context(), productID)
	if err != nil {
		return err
	}

	resp := &model.ProductResponse{
		ID:          product.ID.String(),
		Name:        product.Name,
		Price:       product.Price,
		Description: product.Description,
		CreatedAt:   product.CreatedAt.Format("2006-01-02T15:04:05Z07:00"),
		UpdatedAt:   product.UpdatedAt.Format("2006-01-02T15:04:05Z07:00"),
	}

	return c.Status(fiber.StatusOK).
		JSON(formatter.NewSuccessResponse(formatter.Success, "Product retrieved successfully", resp))
}

// @Tags         Products
// @Summary      Update a product
// @Description  Update product by ID (partial update supported)
// @Security     BearerAuth
// @Accept       json
// @Produce      json
// @Param        productId  path      string                      true  "Product UUID"
// @Param        request    body      model.UpdateProductRequest  true  "Product data"
// @Success      200        {object}  model.ProductResponse
// @Failure      400        {object}  model.ErrorInvalidRequest
// @Failure      401        {object}  model.ErrorUnauthorized
// @Failure      403        {object}  model.ErrorForbidden
// @Failure      404        {object}  model.ErrorNotFound
// @Router       /v1/products/{productId} [patch]
func (h *ProductHandlerImpl) UpdateProduct(c *fiber.Ctx) error {
	productID := c.Params("productId")

	if _, err := uuid.Parse(productID); err != nil {
		return fiber.NewError(fiber.StatusBadRequest, "Invalid product ID")
	}

	var req model.UpdateProductRequest
	if err := c.BodyParser(&req); err != nil {
		golog.Error("Error parsing request body", err)
		return fiber.NewError(fiber.StatusBadRequest, "Invalid request body")
	}

	product, err := h.ProductService.UpdateProduct(c.Context(), productID, &req)
	if err != nil {
		return err
	}

	resp := &model.ProductResponse{
		ID:          product.ID.String(),
		Name:        product.Name,
		Price:       product.Price,
		Description: product.Description,
		CreatedAt:   product.CreatedAt.Format("2006-01-02T15:04:05Z07:00"),
		UpdatedAt:   product.UpdatedAt.Format("2006-01-02T15:04:05Z07:00"),
	}

	return c.Status(fiber.StatusOK).
		JSON(formatter.NewSuccessResponse(formatter.Success, "Product updated successfully", resp))
}

// @Tags         Products
// @Summary      Delete a product
// @Description  Delete product by ID
// @Security     BearerAuth
// @Accept       json
// @Produce      json
// @Param        productId  path      string  true  "Product UUID"
// @Success      200        {object}  formatter.SuccessResponse
// @Failure      400        {object}  model.ErrorInvalidRequest
// @Failure      401        {object}  model.ErrorUnauthorized
// @Failure      403        {object}  model.ErrorForbidden
// @Failure      404        {object}  model.ErrorNotFound
// @Router       /v1/products/{productId} [delete]
func (h *ProductHandlerImpl) DeleteProduct(c *fiber.Ctx) error {
	productID := c.Params("productId")

	if _, err := uuid.Parse(productID); err != nil {
		return fiber.NewError(fiber.StatusBadRequest, "Invalid product ID")
	}

	if err := h.ProductService.DeleteProduct(c.Context(), productID); err != nil {
		return err
	}

	return c.Status(fiber.StatusOK).
		JSON(formatter.NewSuccessResponse(formatter.Success, "Product deleted successfully", nil))
}

// @Tags         Products
// @Summary      List products
// @Description  Get paginated list of products
// @Security     BearerAuth
// @Accept       json
// @Produce      json
// @Param        page   query     int  false  "Page number"  default(1)
// @Param        limit  query     int  false  "Items per page"  default(10)
// @Success      200    {object}  formatter.SuccessResponseWithMetadata{data=[]model.ProductResponse,metadata=formatter.Metadata}
// @Failure      400    {object}  model.ErrorInvalidRequest
// @Failure      401    {object}  model.ErrorUnauthorized
// @Router       /v1/products [get]
func (h *ProductHandlerImpl) ListProducts(c *fiber.Ctx) error {
	query := &model.ListProductsRequest{
		Page:  c.QueryInt("page", 1),
		Limit: c.QueryInt("limit", 10),
	}

	products, totalResults, err := h.ProductService.ListProducts(c.Context(), query)
	if err != nil {
		return err
	}

	resp := make([]model.ProductResponse, len(products))
	for i, product := range products {
		resp[i] = model.ProductResponse{
			ID:          product.ID.String(),
			Name:        product.Name,
			Price:       product.Price,
			Description: product.Description,
			CreatedAt:   product.CreatedAt.Format("2006-01-02T15:04:05Z07:00"),
			UpdatedAt:   product.UpdatedAt.Format("2006-01-02T15:04:05Z07:00"),
		}
	}

	return c.Status(fiber.StatusOK).
		JSON(formatter.NewSuccessResponseWithMetadata(formatter.Success, "Products retrieved successfully", resp, formatter.Metadata{
			Page:         query.Page,
			Limit:        query.Limit,
			TotalPages:   int64(math.Ceil(float64(totalResults) / float64(query.Limit))),
			TotalResults: totalResults,
		}))
}
```

**Register in Bootstrap:**

File: `internal/bootstrap/application.go` - Add to `RegisterHandlers()`:

```go
func RegisterHandlers() {
	// ... existing code ...
	appContainer.RegisterService("productHandler", new(handler.ProductHandlerImpl))
}
```

**Commit:**
```bash
git add internal/application/handler/product_handler.go
git add internal/bootstrap/application.go
git commit -m "feat: add ProductHandler"
```

## Step 8: Add Routes

**File:** `internal/application/router/router.go`

Add ProductHandler field to Router struct:

```go
type Router struct {
	App                *rest.Fiber                `inject:"rest"`
	Conf               *config.Config             `inject:"config"`
	HealthCheckHandler handler.HealthCheckHandler `inject:"healthCheckHandler"`
	AuthHandler        handler.AuthHandler        `inject:"authHandler"`
	UserHandler        handler.UserHandler        `inject:"userHandler"`
	AuthMiddleware     middleware.Auth            `inject:"authMiddleware"`
	ProductHandler     handler.ProductHandler     `inject:"productHandler"`
}
```

In `Startup()` function, add:

```go
product := v1.Group("/products")
product.Post("/", r.AuthMiddleware.JWTAuth("manageProducts"), r.ProductHandler.CreateProduct)
product.Get("/", r.AuthMiddleware.JWTAuth(), r.ProductHandler.ListProducts)
product.Get("/:productId", r.AuthMiddleware.JWTAuth(), r.ProductHandler.GetProduct)
product.Patch("/:productId", r.AuthMiddleware.JWTAuth("manageProducts"), r.ProductHandler.UpdateProduct)
product.Delete("/:productId", r.AuthMiddleware.JWTAuth("manageProducts"), r.ProductHandler.DeleteProduct)
```

**Note:** The `"manageProducts"` permission needs to be added to `config/roles.go` for admins.

**Commit:**
```bash
git add internal/application/router/router.go
git commit -m "feat: add Product routes"
```

## Step 9: Generate Swagger Docs

```bash
make swagger
```

This updates `docs/swagger.yaml` with the new endpoints.

**Commit:**
```bash
git add docs/
git commit -m "docs: update swagger for Product endpoints"
```

## Step 10: Write Tests

**File:** `internal/adapter/database/repository/product_repository_test.go`

```go
package repository

import (
	"app/internal/adapter/database"
	"app/internal/domain"
	"context"
	"testing"

	"github.com/stretchr/testify/suite"
	"go.uber.org/mock/gomock"
	"gorm.io/driver/sqlite"
	"gorm.io/gorm"
)

type ProductRepositoryTestSuite struct {
	suite.Suite
	mockCtrl *gomock.Controller
	gormDB   *gorm.DB
	repo     *ProductRepositoryImpl
}

func (s *ProductRepositoryTestSuite) SetupTest() {
	s.mockCtrl = gomock.NewController(s.T())
	db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
	s.Require().NoError(err)
	db.AutoMigrate(&domain.Product{})
	s.gormDB = db

	mockDB := database.NewMockDatabaseAdapter(s.mockCtrl)
	mockDB.EXPECT().GetDB().Return(db).AnyTimes()

	s.repo = &ProductRepositoryImpl{DB: mockDB}
}

func (s *ProductRepositoryTestSuite) TearDownTest() {
	s.mockCtrl.Finish()
}

func (s *ProductRepositoryTestSuite) TestCreate() {
	product := &domain.Product{
		Name:  "Test Product",
		Price: 29.99,
	}
	created, err := s.repo.Create(context.Background(), product)
	s.NoError(err)
	s.NotZero(created.ID)
}

func (s *ProductRepositoryTestSuite) TestGetByID() {
	product := &domain.Product{
		Name:  "Test Product",
		Price: 29.99,
	}
	s.repo.Create(context.Background(), product)

	found, err := s.repo.GetByID(context.Background(), product.ID.String())
	s.NoError(err)
	s.Equal(product.Name, found.Name)
	s.Equal(product.Price, found.Price)
}

func (s *ProductRepositoryTestSuite) TestUpdate() {
	product := &domain.Product{
		Name:  "Test Product",
		Price: 29.99,
	}
	s.repo.Create(context.Background(), product)

	product.Name = "Updated Product"
	product.Price = 39.99
	updated, err := s.repo.Update(context.Background(), product)
	s.NoError(err)
	s.Equal("Updated Product", updated.Name)
	s.Equal(39.99, updated.Price)
}

func (s *ProductRepositoryTestSuite) TestDelete() {
	product := &domain.Product{
		Name:  "Test Product",
		Price: 29.99,
	}
	s.repo.Create(context.Background(), product)

	err := s.repo.Delete(context.Background(), product.ID.String())
	s.NoError(err)

	_, err = s.repo.GetByID(context.Background(), product.ID.String())
	s.Error(err)
}

func (s *ProductRepositoryTestSuite) TestList() {
	// Create test products
	for i := 1; i <= 5; i++ {
		product := &domain.Product{
			Name:  "Product " + string(rune('0'+i)),
			Price: float64(i) * 10.0,
		}
		s.repo.Create(context.Background(), product)
	}

	products, total, err := s.repo.List(context.Background(), 10, 0)
	s.NoError(err)
	s.Len(products, 5)
	s.Equal(int64(5), total)
}

func TestProductRepositorySuite(t *testing.T) {
	suite.Run(t, new(ProductRepositoryTestSuite))
}
```

**Run tests:**
```bash
make tests-TestProductRepository
```

**Commit:**
```bash
git add internal/adapter/database/repository/product_repository_test.go
git commit -m "test: add ProductRepository tests"
```

## Step 11: Create Database Migration

```bash
make migration-product
```

Edit the created migration file:

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_products_name ON products(name);
```

**Run migration:**
```bash
make migrate-up
```

## Step 12: Test the Feature

```bash
# Start the server
make start

# First, login to get JWT token
TOKEN=$(curl -s -X POST http://localhost:8888/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "your_password"
  }' | jq -r '.data.accessToken')

# Test create product
curl -X POST http://localhost:8888/v1/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Test Product",
    "price": 29.99,
    "description": "A test product"
  }'

# Test list products
curl http://localhost:8888/v1/products \
  -H "Authorization: Bearer $TOKEN"

# Test get product by ID (replace with actual UUID)
curl http://localhost:8888/v1/products/{uuid} \
  -H "Authorization: Bearer $TOKEN"
```

## Complete Workflow Diagram

```mermaid
graph TD
    A[1. Domain Entity] --> B[2. Domain Errors]
    B --> C[3. Repository Interface]
    C --> D[4. Repository Implementation]
    D --> E[5. Service Layer]
    E --> F[6. Request/Response Models]
    F --> G[7. Handler Layer]
    G --> H[8. Routes]
    H --> I[9. Swagger Docs]
    I --> J[10. Tests]
    J --> K[11. Migration]
    K --> L[12. Integration Test]
```

## Checklist for Adding Features

- [ ] Create domain entity with UUID and validation tags
- [ ] Create domain errors in `internal/domain/myerrors/`
- [ ] Define repository interface
- [ ] Implement repository with DatabaseAdapter inject tag
- [ ] Register repository in DI container with `RegisterService()`
- [ ] Create service interface and implementation with inject tags
- [ ] Register service in DI container
- [ ] Create request/response models
- [ ] Create handler with Swagger annotations and inject tags
- [ ] Register handler in DI container
- [ ] Add routes with authentication and permissions
- [ ] Generate Swagger docs
- [ ] Write tests with mocked DatabaseAdapter
- [ ] Create migration with singular table name
- [ ] Test end-to-end with JWT token

## See Also

- [Architecture Overview](../contributors/Architecture-Overview) - Understanding the layers
- [Testing Strategy](../contributors/Testing-Strategy) - Writing tests
- [Database Migrations](Database-Migrations) - Migration guide
