# Go — Extended Module Example

## Module layout

```
myapp/
├── go.mod
├── go.sum
│
├── core/
│   ├── contracts/
│   │   ├── batch_repository.go
│   │   ├── workflow_repository.go
│   │   └── json_serializer.go
│   ├── model/
│   │   ├── batch.go
│   │   └── workflow.go
│   ├── usecases/
│   │   ├── create_batch.go
│   │   └── create_batch_error.go
│   └── usecases_test/
│       └── create_batch_test.go
│
├── boundaries/
│   ├── sqlserver/
│   │   ├── batch_repository.go
│   │   └── workflow_repository.go
│   ├── json/
│   │   └── json_serializer.go
│   └── azurestorage/
│       └── page_storage.go
│
└── api/
    ├── digitalization/
    │   ├── main.go
    │   └── handlers/
    │       └── batch_handler.go
    └── integration/
        ├── main.go
        └── handlers/
            └── batch_handler.go
```

## go.mod — one module, internal packages enforce the boundary

```go
module github.com/example/myapp

go 1.22

require (
    github.com/jmoiron/sqlx v1.3.5
    github.com/go-chi/chi/v5 v5.0.11
    github.com/Azure/azure-sdk-for-go/sdk/storage/azblob v1.3.0
)
```

Go does not have separate compiled packages the way .NET or Rust workspaces do, so the
boundary is enforced by **import discipline**, not the compiler alone:

```go
// core/usecases/create_batch.go
package usecases

import (
    "github.com/example/myapp/core/contracts" // OK — same layer
    "github.com/example/myapp/core/model"      // OK — same layer
)

// Importing "github.com/example/myapp/boundaries/sqlserver" here would compile —
// Go will not stop you. This is why a lint rule (see below) matters more in Go
// than in C# or Rust, where the compiler enforces it structurally.
```

## Enforcing the rule with a lint check

Add a dependency-direction check to CI so a `core/...` package can never import
`boundaries/...` or `api/...`:

```yaml
# .golangci.yml
linters-settings:
  depguard:
    rules:
      core-no-outward-deps:
        files:
          - "core/**/*.go"
        deny:
          - pkg: "github.com/example/myapp/boundaries"
            desc: "core must not depend on boundaries — see solution-structure skill"
          - pkg: "github.com/example/myapp/api"
            desc: "core must not depend on api"
```

## Contracts

```go
// core/contracts/batch_repository.go
package contracts

import "github.com/example/myapp/core/model"

type BatchRepositoryPort interface {
    Persist(req model.CreateBatchRequest) (model.BatchCreateResponse, error)
    FindByID(id int64) (model.Batch, error)
    UpdateBatchName(id int64) (model.BatchCreateResponse, error)
    LogAction(log model.BatchActionLog) error
}
```

## Boundary implementation

```go
// boundaries/sqlserver/batch_repository.go
package sqlserver

import (
    "github.com/example/myapp/core/contracts"
    "github.com/example/myapp/core/model"
    "github.com/jmoiron/sqlx"
)

// BatchRepository implements contracts.BatchRepositoryPort.
// It is the only package in the module that imports sqlx.
type BatchRepository struct {
    db *sqlx.DB
}

func NewBatchRepository(db *sqlx.DB) *BatchRepository {
    return &BatchRepository{db: db}
}

func (r *BatchRepository) Persist(req model.CreateBatchRequest) (model.BatchCreateResponse, error) {
    // ... sqlx-specific implementation
}

func (r *BatchRepository) FindByID(id int64) (model.Batch, error) {
    // ...
}

// Compile-time assertion that BatchRepository satisfies the contract.
// Fails to build if a method is missing or has the wrong signature.
var _ contracts.BatchRepositoryPort = (*BatchRepository)(nil)
```

## Assembly point — main.go wires everything

```go
// api/digitalization/main.go
package main

import (
    "database/sql"

    "github.com/example/myapp/boundaries/json"
    "github.com/example/myapp/boundaries/sqlserver"
    "github.com/example/myapp/core/contracts"
    "github.com/example/myapp/core/usecases"
    "github.com/go-chi/chi/v5"
)

func main() {
    db := connectDB()

    // This is the only place a contract is paired with an implementation.
    var batchRepo contracts.BatchRepositoryPort = sqlserver.NewBatchRepository(sqlx.NewDb(db, "sqlserver"))
    var serializer contracts.JsonSerializer = json.NewSerializer()

    createBatch := usecases.NewCreateBatch(batchRepo)

    r := chi.NewRouter()
    r.Post("/api/batches", newBatchHandler(createBatch, serializer).Create)

    http.ListenAndServe(":8080", r)
}
```

## Two APIs, same boundaries, no duplication

```go
// api/integration/main.go
package main

import (
    "github.com/example/myapp/boundaries/sqlserver" // same boundary package
    "github.com/example/myapp/core/usecases"         // same use case
)

func main() {
    db := connectDB()
    batchRepo := sqlserver.NewBatchRepository(sqlx.NewDb(db, "sqlserver"))
    createBatch := usecases.NewCreateBatch(batchRepo) // identical wiring, different router

    r := chi.NewRouter()
    r.Use(apiKeyAuthMiddleware) // different auth than api/digitalization
    r.Post("/integration/v1/batches", newIntegrationHandler(createBatch).Create)

    http.ListenAndServe(":8081", r)
}
```

## Testing core without any boundary

```go
// core/usecases_test/create_batch_test.go
package usecases_test

type fakeBatchRepository struct {
    saved []model.Batch
}

func (f *fakeBatchRepository) Persist(req model.CreateBatchRequest) (model.BatchCreateResponse, error) {
    batch := model.Batch{ID: int64(len(f.saved) + 1), WorkflowID: req.WorkflowID}
    f.saved = append(f.saved, batch)
    return model.BatchCreateResponse{CreatedBatch: batch}, nil
}

func TestCreateBatch_PersistsAndReturnsTheNewBatch(t *testing.T) {
    repo := &fakeBatchRepository{}
    uc := usecases.NewCreateBatch(repo)

    resp, err := uc.Execute(model.CreateBatchRequest{WorkflowID: "wf-1"})

    require.NoError(t, err)
    require.Len(t, repo.saved, 1)
}
```

The test module imports `sqlx` nowhere. If a future change makes `create_batch_test.go`
require a real database connection, that is the signal that a boundary detail leaked
into `core/usecases`.
