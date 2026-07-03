# Rust Reference Patterns

## Full use case template

```rust
use crate::contracts::{
    BatchActionLog, BatchActionLogEvent, BatchCreateResponse,
    BatchRepositoryPort, CreateBatchPort, CreateBatchRequest,
    WorkflowRepositoryPort,
};

/// Encapsulates the business logic for creating a batch.
///
/// Generic parameters are the "ports" of the hexagonal boundary.
/// The compiler verifies at compile time that each dependency
/// satisfies its contract — zero runtime overhead.
///
/// # Side effects
/// If the workflow `auto_name` contains `%BatchNumber%`, the batch
/// name is updated after creation as a second repository call.
pub struct CreateBatch<P, B, W>
where
    P: CreateBatchPort,
    B: BatchRepositoryPort,
    W: WorkflowRepositoryPort,
{
    port:          P,
    batch_repo:    B,
    workflow_repo: W,
}

impl<P, B, W> CreateBatch<P, B, W>
where
    P: CreateBatchPort,
    B: BatchRepositoryPort,
    W: WorkflowRepositoryPort,
{
    /// Constructs the use case. Ownership of all dependencies
    /// passes to the use case — no aliasing, no dangling references.
    pub fn new(port: P, batch_repo: B, workflow_repo: W) -> Self {
        Self { port, batch_repo, workflow_repo }
    }

    /// The single public entry point for this use case.
    ///
    /// # Returns
    /// - `Ok(BatchCreateResponse)` on success.
    /// - `Err(CreateBatchError::Validation(msgs))` if preconditions fail.
    /// - `Err(CreateBatchError::Execution(e))` if the repository fails.
    pub fn execute(&self) -> Result<BatchCreateResponse, CreateBatchError> {
        let req = self.port.build_request(); // built exactly once

        let errors = self.validate(&req);
        if !errors.is_empty() {
            return Err(CreateBatchError::Validation(errors));
        }

        // map_err wraps RepositoryError → CreateBatchError::Execution.
        // The ? operator propagates it immediately, keeping the happy path clean.
        let mut response = self.batch_repo
            .persist(req)
            .map_err(CreateBatchError::Execution)?;

        if response.created_batch.workflow.auto_name.contains("%BatchNumber%") {
            response = self.batch_repo
                .update_batch_name(&response.created_batch.id)
                .map_err(CreateBatchError::Execution)?;
        }

        let log = BatchActionLog::new(
            "Batch created",
            BatchActionLogEvent::BatchCreated,
            &response.created_batch.id,
        );
        self.batch_repo
            .log_action(log)
            .map_err(CreateBatchError::Execution)?;

        Ok(response)
    }

    // Private: not callable from outside. The caller cannot skip validation.
    fn validate(&self, req: &CreateBatchRequest) -> Vec<String> {
        let mut errors = Vec::new();

        if req.workflow_id.trim().is_empty() {
            errors.push("workflow_id is required".into());
        }
        if req.client_id.trim().is_empty() {
            errors.push("client_id is required".into());
        }
        if !self.workflow_repo.exists(&req.workflow_id) {
            errors.push("workflow not found".into());
        }

        errors
    }
}
```

## Domain error type

```rust
/// Domain-specific error for CreateBatch.
///
/// The enum forces exhaustive matching — the compiler rejects any
/// caller that handles only one variant.
#[derive(Debug)]
pub enum CreateBatchError {
    /// Preconditions were not met. Contains all validation messages.
    Validation(Vec<String>),

    /// A repository operation failed at runtime.
    Execution(RepositoryError),
}

impl std::fmt::Display for CreateBatchError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::Validation(msgs) => write!(f, "{}", msgs.join("; ")),
            Self::Execution(e)     => write!(f, "{}", e),
        }
    }
}
```

## Ports (traits)

```rust
pub trait CreateBatchPort {
    fn build_request(&self) -> CreateBatchRequest;
}

pub trait BatchRepositoryPort {
    fn persist(&self, req: CreateBatchRequest) -> Result<BatchCreateResponse, RepositoryError>;
    fn update_batch_name(&self, id: &str) -> Result<BatchCreateResponse, RepositoryError>;
    fn log_action(&self, log: BatchActionLog) -> Result<(), RepositoryError>;
}

pub trait WorkflowRepositoryPort {
    fn exists(&self, workflow_id: &str) -> bool;
}
```

## Caller (HTTP handler with Axum)

```rust
pub async fn create_batch(
    State(state): State<AppState>,
    Json(body): Json<CreateBatchBody>,
) -> impl IntoResponse {
    let port = HttpCreateBatchPort::new(body);
    let uc = CreateBatch::new(port, state.batch_repo, state.workflow_repo);

    // Exhaustive match: the compiler ensures both variants are handled.
    match uc.execute() {
        Ok(response) =>
            (StatusCode::CREATED, Json(response)).into_response(),

        Err(CreateBatchError::Validation(msgs)) =>
            (StatusCode::BAD_REQUEST, Json(msgs)).into_response(),

        Err(CreateBatchError::Execution(e)) =>
            (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()).into_response(),
    }
}
```
