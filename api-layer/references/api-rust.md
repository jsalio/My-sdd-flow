# Rust — Extended API Examples

## Full Axum router with JWT and utoipa (OpenAPI)

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    middleware,
    response::IntoResponse,
    routing::{get, patch, post},
    Json, Router,
};
use utoipa::OpenApi;

/// OpenAPI spec — generated from doc comments and utoipa macros
#[derive(OpenApi)]
#[openapi(
    paths(create_batch, get_batch_by_id, release_batch),
    components(schemas(CreateBatchRequest, BatchCreateResponse, GetBatchByIdResponse)),
    tags((name = "batches", description = "Batch management")),
    security(("bearer_auth" = []))
)]
pub struct BatchApiDoc;

/// Groups all batch routes with shared JWT middleware.
/// Policy declared once at the router level.
pub fn batch_router(state: AppState) -> Router {
    Router::new()
        .route("/api/batches", post(create_batch))
        .route("/api/batches/:id", get(get_batch_by_id))
        .route("/api/batches/:id/release", patch(release_batch))
        .layer(middleware::from_fn_with_state(state.clone(), jwt_auth))
        .with_state(state)
}

/// Create a new batch for the given workflow.
///
/// Returns 201 on success, 400 on validation failure, 500 on execution failure.
#[utoipa::path(
    post,
    path = "/api/batches",
    request_body = CreateBatchRequest,
    responses(
        (status = 201, description = "Batch created", body = BatchCreateResponse),
        (status = 400, description = "Validation failed", body = Vec<String>),
        (status = 401, description = "Unauthorized"),
        (status = 500, description = "Internal server error"),
    ),
    security(("bearer_auth" = []))
)]
pub async fn create_batch(
    State(state): State<AppState>,
    Json(body): Json<CreateBatchRequest>,
) -> impl IntoResponse {
    let port = HttpCreateBatchPort::new(body);
    let uc = CreateBatch::new(port, state.batch_repo, state.workflow_repo);

    match uc.execute() {
        Ok(response) =>
            (StatusCode::CREATED, Json(response)).into_response(),
        Err(CreateBatchError::Validation(msgs)) =>
            (StatusCode::BAD_REQUEST, Json(msgs)).into_response(),
        Err(CreateBatchError::Execution(e)) =>
            (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()).into_response(),
    }
}

/// Retrieve a batch by its identifier.
#[utoipa::path(
    get,
    path = "/api/batches/{id}",
    params(("id" = i64, Path, description = "Batch identifier")),
    responses(
        (status = 200, description = "Batch found", body = GetBatchByIdResponse),
        (status = 401, description = "Unauthorized"),
        (status = 404, description = "Batch not found"),
        (status = 500, description = "Internal server error"),
    ),
    security(("bearer_auth" = []))
)]
pub async fn get_batch_by_id(
    State(state): State<AppState>,
    Path(id): Path<i64>,
) -> impl IntoResponse {
    let port = HttpGetBatchByIdPort::new(id);
    let uc = GetBatchById::new(state.batch_repo, port);

    match uc.execute() {
        Ok(response) if response.success =>
            (StatusCode::OK, Json(response)).into_response(),
        Ok(_) =>
            StatusCode::NOT_FOUND.into_response(),
        Err(e) =>
            (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()).into_response(),
    }
}

/// Release a batch, making its documents available downstream.
/// Requires the Release role.
#[utoipa::path(
    patch,
    path = "/api/batches/{id}/release",
    params(("id" = i64, Path, description = "Batch identifier")),
    responses(
        (status = 200, description = "Released"),
        (status = 400, description = "Cannot release in current state", body = Vec<String>),
        (status = 401, description = "Unauthorized"),
        (status = 403, description = "Missing Release role"),
        (status = 500, description = "Internal server error"),
    ),
    security(("bearer_auth" = []))
)]
pub async fn release_batch(
    State(state): State<AppState>,
    Path(id): Path<i64>,
    Extension(claims): Extension<JwtClaims>,  // injected by jwt_auth middleware
) -> impl IntoResponse {
    // Role check at the handler — Axum doesn't have controller-level [Authorize(Roles)]
    if !claims.has_role("Release") {
        return StatusCode::FORBIDDEN.into_response();
    }

    let port = HttpReleaseBatchPort::new(id, claims);
    let uc = ReleaseBatch::new(state.batch_repo, port);

    match uc.execute() {
        Ok(_) =>
            StatusCode::OK.into_response(),
        Err(ReleaseBatchError::Validation(msgs)) =>
            (StatusCode::BAD_REQUEST, Json(msgs)).into_response(),
        Err(ReleaseBatchError::Execution(e)) =>
            (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()).into_response(),
    }
}
```

## Main — wire everything together

```rust
#[tokio::main]
async fn main() {
    let pool = PgPool::connect(&env::var("DATABASE_URL").unwrap()).await.unwrap();
    let batch_repo = Arc::new(BatchRepository::new(pool.clone()));
    let workflow_repo = Arc::new(WorkflowRepository::new(pool));

    let state = AppState { batch_repo, workflow_repo };

    // OpenAPI / Swagger UI served at /swagger-ui
    let (router, api) = OpenApiRouter::with_openapi(BatchApiDoc::openapi())
        .nest("/", batch_router(state))
        .split_for_parts();

    let router = router
        .merge(SwaggerUi::new("/swagger-ui").url("/api-docs/openapi.json", api));

    axum::Server::bind(&"0.0.0.0:8080".parse().unwrap())
        .serve(router.into_make_service())
        .await
        .unwrap();
}
```
