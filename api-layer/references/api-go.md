# Go — Extended API Examples

## Full handler with middleware and OpenAPI comments

```go
package handlers

// BatchHandler exposes batch management operations.
// All routes require JWT authentication unless noted.
type BatchHandler struct {
    batchRepo    contracts.BatchRepositoryPort
    workflowRepo contracts.WorkflowRepositoryPort
}

func NewBatchHandler(
    batchRepo contracts.BatchRepositoryPort,
    workflowRepo contracts.WorkflowRepositoryPort,
) *BatchHandler {
    return &BatchHandler{batchRepo, workflowRepo}
}

// RegisterRoutes wires all batch endpoints.
// JWT middleware declared once at group level — not per route.
func (h *BatchHandler) RegisterRoutes(r chi.Router) {
    r.Group(func(r chi.Router) {
        r.Use(middleware.JWTAuth)
        r.Post("/api/batches", h.Create)
        r.Get("/api/batches/{id}", h.GetById)

        // Role-specific middleware applied only to this route
        r.With(middleware.RequireRole("Release")).
            Patch("/api/batches/{id}/release", h.Release)
    })
}

// Create godoc
// @Summary      Create a new batch
// @Description  Creates a new batch for the given workflow
// @Tags         batches
// @Accept       json
// @Produce      json
// @Param        request  body      CreateBatchRequest  true  "Batch creation data"
// @Success      201      {object}  BatchCreateResponse
// @Failure      400      {array}   string  "Validation errors"
// @Failure      401      {string}  string  "Unauthorized"
// @Failure      500      {string}  string  "Internal server error"
// @Security     BearerAuth
// @Router       /api/batches [post]
func (h *BatchHandler) Create(w http.ResponseWriter, r *http.Request) {
    port := ports.NewHttpCreateBatchPort(r)
    uc, err := usecases.NewCreateBatch(port, h.batchRepo, h.workflowRepo)
    if err != nil {
        writeJSON(w, http.StatusInternalServerError, err.Error())
        return
    }

    response, batchErr := uc.Execute()
    if batchErr != nil {
        switch batchErr.Kind {
        case usecases.ValidationError:
            writeJSON(w, http.StatusBadRequest, batchErr.Messages)
        case usecases.ExecutionError:
            writeJSON(w, http.StatusInternalServerError, batchErr.Error())
        }
        return
    }

    w.Header().Set("Location", fmt.Sprintf("/api/batches/%d", response.CreatedBatch.ID))
    writeJSON(w, http.StatusCreated, response)
}

// GetById godoc
// @Summary      Get a batch by ID
// @Tags         batches
// @Produce      json
// @Param        id   path      int  true  "Batch ID"
// @Success      200  {object}  GetBatchByIdResponse
// @Failure      401  {string}  string  "Unauthorized"
// @Failure      404  {string}  string  "Not found"
// @Failure      500  {string}  string  "Internal server error"
// @Security     BearerAuth
// @Router       /api/batches/{id} [get]
func (h *BatchHandler) GetById(w http.ResponseWriter, r *http.Request) {
    id, err := strconv.ParseInt(chi.URLParam(r, "id"), 10, 64)
    if err != nil {
        writeJSON(w, http.StatusBadRequest, "invalid batch id")
        return
    }

    port := ports.NewHttpGetBatchByIdPort(id)
    uc, _ := usecases.NewGetBatchById(h.batchRepo, port)

    response, batchErr := uc.Execute()
    if batchErr != nil {
        writeJSON(w, http.StatusInternalServerError, batchErr.Error())
        return
    }

    if !response.Success {
        writeJSON(w, http.StatusNotFound, "batch not found")
        return
    }

    writeJSON(w, http.StatusOK, response)
}
```

## Swagger / OpenAPI setup in main.go

```go
func main() {
    r := chi.NewRouter()

    // Global middleware
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)

    // Swagger UI
    r.Get("/swagger/*", httpSwagger.Handler(
        httpSwagger.URL("/swagger/doc.json"),
    ))

    // Wire dependencies
    db := infrastructure.NewDatabase()
    batchRepo := sqlserver.NewBatchRepository(db)
    workflowRepo := sqlserver.NewWorkflowRepository(db)

    // Register handlers
    batchHandler := handlers.NewBatchHandler(batchRepo, workflowRepo)
    batchHandler.RegisterRoutes(r)

    http.ListenAndServe(":8080", r)
}
```

## Integration API — same use cases, different auth

```go
// BatchIntegrationHandler exposes batch operations for external partners.
// Auth via API key header, not JWT.
type BatchIntegrationHandler struct {
    batchRepo    contracts.BatchRepositoryPort
    workflowRepo contracts.WorkflowRepositoryPort
}

func (h *BatchIntegrationHandler) RegisterRoutes(r chi.Router) {
    r.Group(func(r chi.Router) {
        r.Use(middleware.ApiKeyAuth)  // different auth mechanism
        r.Post("/integration/v1/batches", h.Create)
    })
}

// Create — same use case as the main API, different exposure
func (h *BatchIntegrationHandler) Create(w http.ResponseWriter, r *http.Request) {
    port := ports.NewHttpCreateBatchPort(r)
    uc, _ := usecases.NewCreateBatch(port, h.batchRepo, h.workflowRepo)

    response, err := uc.Execute()
    if err != nil {
        switch err.Kind {
        case usecases.ValidationError:
            writeJSON(w, http.StatusBadRequest, err.Messages)
        default:
            writeJSON(w, http.StatusInternalServerError, err.Error())
        }
        return
    }
    writeJSON(w, http.StatusCreated, response)
}
```
