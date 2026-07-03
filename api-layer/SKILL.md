---
name: api-layer
description: >
  Design and implement the API layer of a backend application following
  Jorge's pattern: controllers as pure use case invokers, grouped by HTTP
  resource, with consistent error mapping, DI, JWT, and Swagger documentation.
  Use this skill whenever the user asks to create an endpoint, controller,
  handler, route, or API surface — regardless of language or framework
  (C# Web API, Go/Gin/Chi, Rust/Axum, Python/FastAPI, TypeScript/Express, etc.).
  Triggers on: "create an endpoint", "add a route", "build a controller",
  "expose a use case", "REST API", "HTTP handler", "swagger", "openapi",
  "JWT auth on endpoint", or any request to build the HTTP surface of a
  backend application. Always use together with domain-layer-design and
  contract-composition when building a complete backend feature. Apply this
  skill even when the user does not mention controllers explicitly — if they
  want to expose a use case over HTTP, this is how to structure it.
---

# API Layer — Jorge's Pattern

## What this skill does

Produces the HTTP layer of a backend application. Controllers are pure
invokers — they translate HTTP to domain and domain back to HTTP. Zero
business logic. Zero domain decisions. Always documented. Always wired
by DI. Always protected by JWT unless explicitly public.

Read the four rules first. Then read the controller anatomy. Then read
the language mapping for the target language. Then produce the files.

---

## Relationship with other skills

This skill defines **how the domain is exposed over HTTP**.
`domain-layer-design` defines the use cases being invoked.
`contract-composition` defines the contracts those use cases consume.
`solution-structure` defines where these files live physically.

A complete backend feature requires all four skills working together.

---

## The Four Rules

### 1. Controllers are pure invokers

A controller method does exactly four things and nothing else:

```
1. Extract data from the HTTP request
2. Build the input port with that data
3. Call Execute() on the use case
4. Map the result to an HTTP response
```

If there is an `if` statement making a business decision inside a controller
method, that decision belongs in a use case. The controller never decides
— it invokes and translates.

### 2. Group by HTTP resource, not by domain model

Each controller owns one HTTP resource. The resource is what the client
is operating on, not what the domain touches internally.

```
BatchController     → api/batches
DocumentController  → api/documents
WorkflowController  → api/workflows
```

When an operation touches multiple domain models internally (e.g.
ReleaseBatch touches Batch, Document, and Page), the controller is
determined by the resource the client is acting on — the Batch is being
released, so it belongs in `BatchController`.

The only genuinely ambiguous case is operations that create a relationship
between two resources. Rule: **the resource that receives the action**
owns the endpoint. Assigning a document to a batch → `BatchController`.

### 3. The controller declares the resource and its access policy

The route prefix and authorization attribute live at the controller level,
not repeated on every method. This makes the contract of the resource
visible at a glance.

```csharp
[RoutePrefix("api/batches")]  // ← this controller owns the batches resource
[Authorize]                   // ← all operations require authentication
public class BatchController : ApiController { ... }
```

Method-level exceptions (a public endpoint within an otherwise protected
controller, or a role-specific operation) are annotated on the method.
The general policy lives at the top. Exceptions live where they occur.

### 4. Two APIs exposing the same operations is not duplication

When a system has multiple APIs (e.g. a main app API and an integration
API), each API can have its own `BatchController`. This is correct because:

- The use cases are the same — defined once in Core
- The business logic is the same — not duplicated
- What differs is the exposure contract: auth mechanism, response shape,
  endpoint granularity, Swagger visibility

```
Api.Digitalization/BatchController  ← JWT, full Swagger, app-facing contract
Api.Integration/BatchController     ← API keys, stable contract, partner-facing
```

Both invoke the same `CreateBatch`, `FindBatchById` use cases from Core.
The Core never changes. Only the exposure layer differs.

---

## Controller Anatomy

Every controller has exactly these parts, in this order:

```
1. Route prefix        — declares the HTTP resource
2. Authorization       — declares the access policy for the resource
3. XML/doc comments    — describes what resource this controller manages
4. Constructor         — receives all use case dependencies via DI
5. Action methods      — one method per use case, nothing more
   a. Extract from request
   b. Build the input port
   c. Call Execute()
   d. Map result to HTTP response using consistent error mapping
```

---

## Error Mapping — Always Consistent

The mapping from domain error to HTTP status is always the same across
all controllers in a given API. It is never decided ad-hoc per endpoint.

```
ValidationError   → 400 Bad Request      (client sent invalid data)
ExecutionError    → 500 Internal Server  (something failed at runtime)
NotFound          → 404 Not Found        (resource does not exist)
Unauthorized      → 401 Unauthorized     (not authenticated)
Forbidden         → 403 Forbidden        (authenticated but not allowed)
```

Define this mapping once — as a base controller, middleware, or helper —
and reference it everywhere. Never inline the status code decision.

---

## Documentation Rules for Endpoints

Every endpoint must document:
- What it does in one sentence
- What it receives (request body / path params / query params)
- What it returns on success
- What HTTP errors it can return and why

This is the input for Swagger/OpenAPI. If the doc comment is complete,
the generated Swagger is complete.

---

## Multiple APIs — When and How

Create a separate API project when:
- The consumers are different (internal users vs external partners)
- The auth mechanism is different (JWT vs API keys vs certificates)
- The response contract needs to be independently versioned
- The endpoint granularity differs (fine-grained app vs coarse integration)

Never create a separate API project when:
- You just want a different URL prefix (use versioning instead)
- The only difference is Swagger visibility (use tags/groups instead)

---

## Language Mapping

Read the section for the target language before writing controllers.

### C# — Web API

```csharp
/// <summary>
/// Exposes batch management operations.
/// All operations require authentication.
/// </summary>
[RoutePrefix("api/batches")]
[Authorize]
public sealed class BatchController : ApiController
{
    private readonly ICreateBatchPort _createBatchPort;
    private readonly IBatchRepositoryPort _batchRepository;
    private readonly IWorkflowRepositoryPort _workflowRepository;

    // All dependencies injected — nothing instantiated inside
    public BatchController(
        ICreateBatchPort createBatchPort,
        IBatchRepositoryPort batchRepository,
        IWorkflowRepositoryPort workflowRepository)
    {
        _createBatchPort = createBatchPort;
        _batchRepository = batchRepository;
        _workflowRepository = workflowRepository;
    }

    /// <summary>
    /// Creates a new batch for the given workflow.
    /// </summary>
    /// <returns>
    /// 201 Created with the created batch on success.
    /// 400 Bad Request if the request fails validation.
    /// 500 Internal Server Error if the operation fails at runtime.
    /// </returns>
    [HttpPost]
    [Route("")]
    public IHttpActionResult Create()
    {
        var useCase = new CreateBatch(_createBatchPort, _batchRepository, _workflowRepository);

        return useCase.Execute().Match(
            some: response => (IHttpActionResult)Created($"api/batches/{response.CreatedBatch.Id}", response),
            none: err => err.Kind switch
            {
                CreateBatchError.ErrorKind.Validation => BadRequest(err.Messages),
                CreateBatchError.ErrorKind.Execution  => InternalServerError(err.Cause),
                _ => InternalServerError()
            });
    }

    /// <summary>
    /// Retrieves a batch by its identifier.
    /// </summary>
    /// <param name="id">The batch identifier.</param>
    /// <returns>
    /// 200 OK with the batch on success.
    /// 404 Not Found if no batch exists with the given id.
    /// 500 Internal Server Error if the operation fails at runtime.
    /// </returns>
    [HttpGet]
    [Route("{id:long}")]
    public IHttpActionResult GetById(long id)
    {
        var useCase = new GetBatchById(_batchRepository, new HttpGetBatchByIdPort(id));

        return useCase.Execute().Match(
            some: response => response.Success
                ? (IHttpActionResult)Ok(response)
                : NotFound(),
            none: err => InternalServerError(err.Cause));
    }

    /// <summary>
    /// Releases a batch, making its documents available downstream.
    /// Requires the Release role.
    /// </summary>
    /// <param name="id">The batch identifier.</param>
    /// <returns>
    /// 200 OK on success.
    /// 400 Bad Request if the batch cannot be released in its current state.
    /// 403 Forbidden if the caller does not have the Release role.
    /// 500 Internal Server Error if the operation fails at runtime.
    /// </returns>
    [HttpPatch]
    [Route("{id:long}/release")]
    [Authorize(Roles = "Release")]   // exception to the controller-level policy
    public IHttpActionResult Release(long id)
    {
        var useCase = new ReleaseBatch(_batchRepository, new HttpReleaseBatchPort(id, User));

        return useCase.Execute().Match(
            some: _ => (IHttpActionResult)Ok(),
            none: err => err.Kind switch
            {
                ReleaseBatchError.ErrorKind.Validation => BadRequest(err.Messages),
                ReleaseBatchError.ErrorKind.Execution  => InternalServerError(err.Cause),
                _ => InternalServerError()
            });
    }
}
```

JWT configuration lives in `Startup.cs` / `Program.cs` — never in the controller.
Swagger configuration lives in `Startup.cs` / `Program.cs` — never in the controller.

### Go — Chi / Gin

```go
// BatchHandler exposes batch management operations.
// All routes registered here require authentication via JWT middleware.
type BatchHandler struct {
    batchRepo    contracts.BatchRepositoryPort
    workflowRepo contracts.WorkflowRepositoryPort
}

func NewBatchHandler(batchRepo contracts.BatchRepositoryPort, workflowRepo contracts.WorkflowRepositoryPort) *BatchHandler {
    return &BatchHandler{batchRepo, workflowRepo}
}

// RegisterRoutes wires all batch endpoints to the router.
// JWT middleware is applied at the group level — not per route.
func (h *BatchHandler) RegisterRoutes(r chi.Router) {
    r.Group(func(r chi.Router) {
        r.Use(middleware.JWTAuth)     // policy declared once for the group
        r.Post("/api/batches", h.Create)
        r.Get("/api/batches/{id}", h.GetById)
        r.Patch("/api/batches/{id}/release", h.Release)
    })
}

// Create handles POST /api/batches.
// Returns 201 on success, 400 on validation failure, 500 on execution failure.
func (h *BatchHandler) Create(w http.ResponseWriter, r *http.Request) {
    port := ports.NewHttpCreateBatchPort(r)
    uc, _ := usecases.NewCreateBatch(port, h.batchRepo, h.workflowRepo)

    response, err := uc.Execute()
    if err != nil {
        switch err.Kind {
        case usecases.ValidationError:
            writeJSON(w, http.StatusBadRequest, err.Messages)
        case usecases.ExecutionError:
            writeJSON(w, http.StatusInternalServerError, err.Error())
        }
        return
    }
    writeJSON(w, http.StatusCreated, response)
}
```

### Rust — Axum

```rust
// BatchRouter groups all batch endpoints with shared middleware.
pub fn batch_router(state: AppState) -> Router {
    Router::new()
        .route("/api/batches", post(create_batch))
        .route("/api/batches/:id", get(get_batch_by_id))
        .route("/api/batches/:id/release", patch(release_batch))
        .layer(middleware::from_fn(jwt_auth))  // policy declared once
        .with_state(state)
}

/// POST /api/batches
/// Creates a new batch. Returns 201 on success.
/// Returns 400 on validation failure, 500 on execution failure.
pub async fn create_batch(
    State(state): State<AppState>,
    Json(body): Json<CreateBatchBody>,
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
```

---

## Checklist Before Returning Code

Before presenting API layer code to the user, verify:

- [ ] Controller has zero business logic — only translate, invoke, respond
- [ ] Route prefix declared at controller level, not repeated per method
- [ ] Authorization declared at controller level; exceptions at method level
- [ ] All dependencies injected via constructor — nothing instantiated inside
- [ ] Every action method invokes exactly one use case
- [ ] Error mapping is consistent: ValidationError→400, ExecutionError→500
- [ ] Every endpoint has a doc comment covering: purpose, params, responses, errors
- [ ] JWT configuration lives outside the controller (middleware / startup)
- [ ] Swagger/OpenAPI configuration lives outside the controller (startup)
- [ ] If two APIs expose the same resource, each has its own controller —
      the use cases in Core are shared, the exposure layer is independent

---

## See Also

- `domain-layer-design` — the use cases this layer invokes
- `contract-composition` — the contracts those use cases consume
- `solution-structure` — where Api.* projects live and what they reference
- `references/api-csharp.md` — extended C# examples with Swagger and JWT setup
- `references/api-go.md` — extended Go examples with middleware and OpenAPI
- `references/api-rust.md` — extended Rust examples with Axum and utoipa
