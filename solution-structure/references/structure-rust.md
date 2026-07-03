# Rust — Extended Workspace Example

## Workspace layout

```
workspace/
├── Cargo.toml
│
├── core/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── contracts/
│       │   ├── mod.rs
│       │   ├── batch_repository.rs
│       │   └── json_serializer.rs
│       ├── model/
│       │   ├── mod.rs
│       │   └── batch.rs
│       └── usecases/
│           ├── mod.rs
│           ├── create_batch.rs
│           └── create_batch_error.rs
│
├── boundaries-sqlserver/
│   ├── Cargo.toml
│   └── src/
│       └── lib.rs
│
├── boundaries-json/
│   ├── Cargo.toml
│   └── src/
│       └── lib.rs
│
├── boundaries-azurestorage/
│   ├── Cargo.toml
│   └── src/
│       └── lib.rs
│
├── api-digitalization/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
│
└── api-integration/
    ├── Cargo.toml
    └── src/
        └── main.rs
```

## Workspace Cargo.toml

```toml
[workspace]
resolver = "2"
members = [
    "core",
    "boundaries-sqlserver",
    "boundaries-json",
    "boundaries-azurestorage",
    "api-digitalization",
    "api-integration",
]
```

## core/Cargo.toml — no external dependencies

```toml
[package]
name = "core"
version = "0.1.0"
edition = "2021"

[dependencies]
# Intentionally empty. If a crate appears here — sqlx, serde_json, reqwest,
# anything that talks to the outside world — it no longer compiles as a pure
# domain crate, and every downstream crate inherits that dependency transitively.
```

This is enforced by `cargo`, not by convention: if `core` has no `[dependencies]`
entry for `sqlx`, it is **impossible** for a `sqlx::Row` type to appear anywhere in
`core`'s public API — the crate simply will not compile if someone tries.

## boundaries-sqlserver/Cargo.toml — references core and its technology

```toml
[package]
name = "boundaries-sqlserver"
version = "0.1.0"
edition = "2021"

[dependencies]
core = { path = "../core" }
sqlx = { version = "0.7", features = ["postgres", "runtime-tokio"] }
tokio = { version = "1", features = ["full"] }
```

## Contracts as traits

```rust
// core/src/contracts/batch_repository.rs
use crate::model::{Batch, CreateBatchRequest, BatchCreateResponse};

pub trait BatchRepositoryPort {
    fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError>;
    fn find_by_id(&self, id: i64) -> Result<Batch, RepositoryError>;
    fn update_batch_name(&self, id: i64) -> Result<BatchCreateResponse, RepositoryError>;
}
```

## Boundary implementation

```rust
// boundaries-sqlserver/src/lib.rs
use core::contracts::BatchRepositoryPort;
use core::model::{Batch, CreateBatchRequest, BatchCreateResponse};
use sqlx::PgPool;

/// Implements BatchRepositoryPort against Postgres via sqlx.
/// This crate is the only place in the workspace that imports sqlx.
pub struct BatchRepository {
    pool: PgPool,
}

impl BatchRepository {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }
}

impl BatchRepositoryPort for BatchRepository {
    fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError> {
        // ... sqlx-specific implementation
        todo!()
    }

    fn find_by_id(&self, id: i64) -> Result<Batch, RepositoryError> {
        todo!()
    }

    fn update_batch_name(&self, id: i64) -> Result<BatchCreateResponse, RepositoryError> {
        todo!()
    }
}
```

## api-digitalization/Cargo.toml — the assembly point

```toml
[package]
name = "api-digitalization"
version = "0.1.0"
edition = "2021"

[dependencies]
core = { path = "../core" }
boundaries-sqlserver = { path = "../boundaries-sqlserver" }
boundaries-json = { path = "../boundaries-json" }
boundaries-azurestorage = { path = "../boundaries-azurestorage" }
axum = "0.7"
tokio = { version = "1", features = ["full"] }
```

Only `api-*` crates are allowed to depend on more than one `boundaries-*` crate.
A `boundaries-*` crate depending on another `boundaries-*` crate is a violation of
the same kind the C# and Go examples flag — technologies compose at the assembly
point, never with each other.

## main.rs — wiring contracts to implementations

```rust
// api-digitalization/src/main.rs
use boundaries_sqlserver::BatchRepository;
use boundaries_json::JsonSerializer;
use core::usecases::CreateBatch;

#[tokio::main]
async fn main() {
    let pool = connect_pool().await;

    // The only place in the workspace where a trait object is paired
    // with a concrete implementation.
    let batch_repo = BatchRepository::new(pool.clone());
    let serializer = JsonSerializer::new();

    let create_batch = CreateBatch::new(batch_repo);

    let app = axum::Router::new()
        .route("/api/batches", axum::routing::post(handlers::create_batch))
        .with_state(create_batch);

    axum::Server::bind(&"0.0.0.0:8080".parse().unwrap())
        .serve(app.into_make_service())
        .await
        .unwrap();
}
```

## Two APIs, same boundaries, no duplication

```rust
// api-integration/src/main.rs
use boundaries_sqlserver::BatchRepository; // same crate as api-digitalization
use core::usecases::CreateBatch;           // same use case

#[tokio::main]
async fn main() {
    let pool = connect_pool().await;
    let batch_repo = BatchRepository::new(pool);
    let create_batch = CreateBatch::new(batch_repo); // identical wiring

    let app = axum::Router::new()
        .layer(axum::middleware::from_fn(api_key_auth)) // different auth than digitalization
        .route("/integration/v1/batches", axum::routing::post(handlers::create_batch));

    axum::Server::bind(&"0.0.0.0:8081".parse().unwrap())
        .serve(app.into_make_service())
        .await
        .unwrap();
}
```

## Testing core without any boundary crate

```rust
// core/src/usecases/create_batch.rs (tests module, same crate — zero external deps)
#[cfg(test)]
mod tests {
    use super::*;

    struct FakeBatchRepository {
        saved: std::cell::RefCell<Vec<Batch>>,
    }

    impl BatchRepositoryPort for FakeBatchRepository {
        fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError> {
            let batch = Batch { id: self.saved.borrow().len() as i64 + 1, workflow_id: req.workflow_id };
            self.saved.borrow_mut().push(batch.clone());
            Ok(BatchCreateResponse { created_batch: batch })
        }
        // ... remaining trait methods
    }

    #[test]
    fn create_batch_persists_and_returns_the_new_batch() {
        let repo = FakeBatchRepository { saved: Default::default() };
        let uc = CreateBatch::new(repo);

        let result = uc.execute(CreateBatchRequest { workflow_id: 1 });

        assert!(result.is_ok());
    }
}
```

Because this test lives inside the `core` crate, `cargo test -p core` cannot link
against `sqlx` even by accident — the dependency simply is not in `core/Cargo.toml`.
The workspace makes the isolation a build guarantee, not a code review checklist item.
