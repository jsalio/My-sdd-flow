# Rust — Extended Composition Examples

## Atomic capabilities as traits

```rust
/// Retrieves a single entity by its identifier.
pub trait FindById {
    fn find_by_id(&self, id: i64) -> Result<Batch, RepositoryError>;
}

/// Stores a new entity and returns the creation result.
pub trait Persist {
    fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError>;
}

/// Records a business action that occurred on an entity.
pub trait LogAction {
    fn log_action(&self, log: BatchActionLog) -> Result<(), RepositoryError>;
}

/// Checks whether an entity matching a condition exists.
pub trait Exists {
    fn exists(&self, predicate: impl Fn(&Batch) -> bool) -> bool;
}

/// Updates the name of a batch after creation.
pub trait UpdateBatchName {
    fn update_batch_name(&self, id: i64) -> Result<BatchCreateResponse, RepositoryError>;
}

/// Updates the status of a batch.
pub trait UpdateBatchStatus {
    fn update_status(&self, req: UpdateBatchStatusRequest) -> Result<UpdateBatchStatusResponse, RepositoryError>;
}

/// Returns the volume path for a batch's files.
pub trait GetVolumePath {
    fn get_volume_path(&self, batch_id: i64) -> Result<String, RepositoryError>;
}
```

## Option A — trait bounds on the use case (preferred in Rust)

The use case struct itself declares what it needs. No separate composed
trait required. The compiler enforces everything.

```rust
/// The trait bounds on R ARE the contract for CreateBatch.
/// Explicit, compiler-verified, zero runtime overhead.
pub struct CreateBatch<R>
where
    R: Persist + UpdateBatchName + LogAction,
{
    repo: R,
    port: Box<dyn CreateBatchPort>,
}

pub struct FindBatchById<R>
where
    R: FindById,
{
    repo: R,
    port: Box<dyn FindBatchByIdPort>,
}

pub struct ReleaseBatch<R>
where
    R: FindById + UpdateBatchStatus + LogAction,
{
    repo: R,
    port: Box<dyn ReleaseBatchPort>,
}
```

## Option B — named composed traits with blanket impls

When you want an explicit named contract (useful for documentation or
passing the repository as `dyn`):

```rust
/// Storage contract for CreateBatch.
/// Any type implementing Persist + UpdateBatchName + LogAction
/// automatically satisfies this trait via the blanket impl below.
pub trait CreateBatchRepository: Persist + UpdateBatchName + LogAction {}

/// Blanket impl: no manual implementation needed per concrete type.
impl<T> CreateBatchRepository for T
where
    T: Persist + UpdateBatchName + LogAction,
{}

/// Storage contract for ReleaseBatch.
pub trait ReleaseBatchRepository: FindById + UpdateBatchStatus + LogAction {}

impl<T> ReleaseBatchRepository for T
where
    T: FindById + UpdateBatchStatus + LogAction,
{}
```

## One implementation — all traits

```rust
pub struct BatchRepository {
    pool: PgPool,
}

impl BatchRepository {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }
}

impl Persist for BatchRepository {
    fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError> {
        // ...
    }
}

impl UpdateBatchName for BatchRepository {
    fn update_batch_name(&self, id: i64) -> Result<BatchCreateResponse, RepositoryError> {
        // ...
    }
}

impl LogAction for BatchRepository {
    fn log_action(&self, log: BatchActionLog) -> Result<(), RepositoryError> {
        // ...
    }
}

impl FindById for BatchRepository {
    fn find_by_id(&self, id: i64) -> Result<Batch, RepositoryError> {
        // ...
    }
}

impl UpdateBatchStatus for BatchRepository {
    fn update_status(&self, req: UpdateBatchStatusRequest) -> Result<UpdateBatchStatusResponse, RepositoryError> {
        // ...
    }
}

// BatchRepository now automatically satisfies:
//   CreateBatchRepository  (Persist + UpdateBatchName + LogAction)
//   FindBatchByIdRepository (FindById)
//   ReleaseBatchRepository  (FindById + UpdateBatchStatus + LogAction)
// via the blanket impls above — no extra code needed.
```

## What the use case constructor looks like

```rust
// Before: opaque dependency
pub fn new(repo: impl BatchRepositoryPort) -> Self  // 30 methods

// After: the bounds ARE the documentation
pub fn new(repo: impl Persist + UpdateBatchName + LogAction) -> Self  // 3 capabilities
```
