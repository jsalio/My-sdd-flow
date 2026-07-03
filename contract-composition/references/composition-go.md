# Go — Extended Composition Examples

## Atomic capabilities

```go
package contracts

// FindByID retrieves a single entity by its identifier.
type FindByID interface {
    FindByID(id int64) (Batch, error)
}

// Persist stores a new entity and returns the creation result.
type Persist interface {
    Persist(req CreateBatchRequest) (BatchCreateResponse, error)
}

// LogAction records a business action that occurred on an entity.
type LogAction interface {
    LogAction(log BatchActionLog) error
}

// Exists checks whether an entity matching a condition exists.
type Exists interface {
    Exists(fn func(Batch) bool) bool
}

// UpdateBatchName updates the name of a batch after creation.
type UpdateBatchName interface {
    UpdateBatchName(id int64) (BatchCreateResponse, error)
}

// UpdateBatchStatus updates the status of a batch.
type UpdateBatchStatus interface {
    UpdateStatus(req UpdateBatchStatusRequest) (UpdateBatchStatusResponse, error)
}

// GetVolumePath returns the volume path for a batch's files.
type GetVolumePath interface {
    GetVolumePath(batchID int64) (string, error)
}
```

## Use case contracts — composed via embedding

```go
package contracts

// CreateBatchRepository declares exactly what CreateBatch needs.
// Composed from atomic capabilities — nothing more.
type CreateBatchRepository interface {
    Persist         // store the new batch
    UpdateBatchName // rename if auto_name contains %BatchNumber%
    LogAction       // record the creation event
}

// FindBatchByIDRepository declares what FindBatchByID needs.
type FindBatchByIDRepository interface {
    FindByID
}

// GetBatchByIDRepository declares what GetBatchByID needs.
type GetBatchByIDRepository interface {
    FindByID
    GetVolumePath
}

// ReleaseBatchRepository declares what ReleaseBatch needs.
type ReleaseBatchRepository interface {
    FindByID
    UpdateBatchStatus
    LogAction
}
```

## One implementation — all contracts

```go
package infrastructure

// BatchRepository satisfies all batch repository contracts.
// Go's implicit interfaces mean no explicit declaration is needed —
// if BatchRepository has the methods, it satisfies the interface.
type BatchRepository struct {
    db *sql.DB
}

func NewBatchRepository(db *sql.DB) *BatchRepository {
    return &BatchRepository{db: db}
}

func (r *BatchRepository) Persist(req contracts.CreateBatchRequest) (contracts.BatchCreateResponse, error) {
    // ...
}

func (r *BatchRepository) UpdateBatchName(id int64) (contracts.BatchCreateResponse, error) {
    // ...
}

func (r *BatchRepository) LogAction(log contracts.BatchActionLog) error {
    // ...
}

func (r *BatchRepository) FindByID(id int64) (contracts.Batch, error) {
    // ...
}

func (r *BatchRepository) GetVolumePath(batchID int64) (string, error) {
    // ...
}

func (r *BatchRepository) UpdateStatus(req contracts.UpdateBatchStatusRequest) (contracts.UpdateBatchStatusResponse, error) {
    // ...
}

// BatchRepository implicitly satisfies:
//   contracts.CreateBatchRepository    (Persist + UpdateBatchName + LogAction)
//   contracts.FindBatchByIDRepository  (FindByID)
//   contracts.GetBatchByIDRepository   (FindByID + GetVolumePath)
//   contracts.ReleaseBatchRepository   (FindByID + UpdateBatchStatus + LogAction)
```

## What the use case constructor looks like

```go
// Before: constructor hides what CreateBatch actually needs
func NewCreateBatch(repo IBatchRepositoryPort) (*CreateBatch, error) // 30 methods

// After: constructor IS the documentation
func NewCreateBatch(repo contracts.CreateBatchRepository) (*CreateBatch, error) // 3 methods
```
