# Guide: Adding a New Resource (CRUD)

This guide provides a step-by-step process for adding support for a new resource (e.g., `CraftingMethod`, `Recipe`) to the API, including typical CRUD (Create, Read, Update, Delete) operations and listing.

We'll use `Widget` as a hypothetical example resource.

**Assumptions:** You have already defined the `widgets` table in a new database migration and applied it (see [[Getting Started]]).

## Steps

1.  **Define Domain Model (`internal/domain`)**
    *   Create `internal/domain/widget.go`.
    *   Define the `Widget` struct with fields matching your database table.
    *   Add `db:"..."` tags for `sqlx` mapping and `json:"..."` tags for API responses. Use `sql.Null*` types for nullable fields.
    ```go
    // internal/domain/widget.go
    package domain

    import (
        "database/sql"
        "time"
    )

    type Widget struct {
        ID          uint64         `db:"id" json:"id"`
        Name        string         `db:"name" json:"name"`
        Description sql.NullString `db:"description" json:"description,omitempty"`
        CreatedAt   time.Time      `db:"created_at" json:"created_at"`
        UpdatedAt   time.Time      `db:"updated_at" json:"updated_at"`
        // ... other fields
    }

    // Define filter struct for listing widgets
    type WidgetFilters struct {
        Name *string `schema:"name"`
        // ... other filter fields (use pointers to check if provided)
    }
    ```

2.  **Define Storage Interface (`internal/storage`)**
    *   Create `internal/storage/widget_storage.go`.
    *   Define the `WidgetStore` interface outlining the required data access methods (CRUD + List).
    ```go
    // internal/storage/widget_storage.go
    package storage

    import (
        "context"
        "github.com/yourusername/crafting_api/internal/app/pagination"
        "github.com/yourusername/crafting_api/internal/domain"
    )

    type WidgetStore interface {
        CreateWidget(ctx context.Context, widget *domain.Widget) error
        GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error)
        UpdateWidget(ctx context.Context, widget *domain.Widget) error
        DeleteWidget(ctx context.Context, id uint64) error
        ListWidgets(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) ([]domain.Widget, int64, error)
    }
    ```

3.  **Implement Storage (`internal/storage/mysql`)**
    *   Create `internal/storage/mysql/widget_store.go`.
    *   Define the `mysqlWidgetStore` struct holding the `*sqlx.DB`.
    *   Implement the `WidgetStore` interface methods using `sqlx` and `squirrel` for queries against the `widgets` table. Remember parameterized queries!
    *   Add a constructor `NewMySQLWidgetStore(db *sqlx.DB) storage.WidgetStore`.
    *   Use `storage.ErrNotFound` when appropriate (e.g., in `GetWidgetByID`).
    ```go
    // internal/storage/mysql/widget_store.go
    package mysql

    import (
        "context"
        "database/sql"
        "errors"
        "fmt"

        sq "github.com/Masterminds/squirrel"
        "github.com/jmoiron/sqlx"
        // ... other imports: pagination, domain, storage
    )

    var _ storage.WidgetStore = (*mysqlWidgetStore)(nil) // Compile-time check

    type mysqlWidgetStore struct { db *sqlx.DB }

    func NewMySQLWidgetStore(db *sqlx.DB) storage.WidgetStore {
        return &mysqlWidgetStore{db: db}
    }

    func (s *mysqlWidgetStore) GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error) {
        query := "SELECT ... FROM widgets WHERE id = ?" // Select all fields
        var widget domain.Widget
        err := s.db.GetContext(ctx, &widget, query, id)
        if err != nil {
            if errors.Is(err, sql.ErrNoRows) {
                return nil, storage.ErrNotFound
            }
            return nil, fmt.Errorf("error fetching widget %d: %w", id, err)
        }
        return &widget, nil
    }

    func (s *mysqlWidgetStore) ListWidgets(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) ([]domain.Widget, int64, error) {
        // Implementation similar to ListItems:
        // 1. Use squirrel to build count query with filters
        // 2. Execute count query
        // 3. If count > 0:
        //    a. Use squirrel to build select query with filters, sorting, limit, offset
        //    b. Execute select query
        // 4. Return items, total, err
        panic("implement me") // Placeholder
    }

    // Implement CreateWidget, UpdateWidget, DeleteWidget...
    func (s *mysqlWidgetStore) CreateWidget(ctx context.Context, widget *domain.Widget) error {
        // Use squirrel INSERT or sqlx.NamedExec
        panic("implement me")
    }
    func (s *mysqlWidgetStore) UpdateWidget(ctx context.Context, widget *domain.Widget) error {
        // Use squirrel UPDATE or sqlx.NamedExec WHERE id = :id
         panic("implement me")
     }
    func (s *mysqlWidgetStore) DeleteWidget(ctx context.Context, id uint64) error {
        // Use squirrel DELETE or db.ExecContext
         panic("implement me")
     }
    ```

4.  **Define Service Interface (`internal/service`)**
    *   Create `internal/service/widget_service.go`.
    *   Define the `WidgetService` interface. Methods often mirror the storage layer but might involve more business logic or combine calls. Define request structs (e.g., `CreateWidgetRequest`) if input differs from the domain model or needs validation.
    *   The `List` method should return the generic `PaginatedResponse`.
    ```go
    // internal/service/widget_service.go
    package service

    import (
        "context"
        "github.com/yourusername/crafting_api/internal/app/pagination"
        "github.com/yourusername/crafting_api/internal/domain"
    )

    // Example Request struct for Create
    type CreateWidgetRequest struct {
        Name        string  `json:"name" validate:"required"` // Add validation tags later
        Description *string `json:"description"`
    }
     // Add UpdateWidgetRequest etc.

    type WidgetService interface {
        CreateWidget(ctx context.Context, req CreateWidgetRequest) (*domain.Widget, error)
        GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error)
        // UpdateWidget(ctx context.Context, id uint64, req UpdateWidgetRequest) (*domain.Widget, error)
        DeleteWidget(ctx context.Context, id uint64) error
        ListWidgets(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) (pagination.PaginatedResponse[domain.Widget], error)
    }
    ```

5.  **Implement Service (`internal/service`)**
    *   Create `internal/service/widget_service_impl.go`.
    *   Define the `widgetServiceImpl` struct, embedding the `WidgetStore` interface dependency.
    *   Implement the `WidgetService` interface. Methods will typically call the corresponding `WidgetStore` methods, handle errors (wrapping, mapping), perform business logic/validation, and format list responses using `pagination.NewPaginatedResponse`.
    *   Add a constructor `NewWidgetService(store storage.WidgetStore) WidgetService`.
    *   Ensure the implementation also satisfies `ListService[domain.Widget, domain.WidgetFilters]`.
    ```go
    // internal/service/widget_service_impl.go
    package service

    import (
        "context"
        "errors"
        "fmt"
        // ... other imports: pagination, domain, storage
    )

    var _ WidgetService = (*widgetServiceImpl)(nil)                               // Compile-time check
    var _ ListService[domain.Widget, domain.WidgetFilters] = (*widgetServiceImpl)(nil) // Compile-time check for generics

    type widgetServiceImpl struct {
        widgetStore storage.WidgetStore
    }

    func NewWidgetService(store storage.WidgetStore) WidgetService {
        return &widgetServiceImpl{widgetStore: store}
    }

    func (s *widgetServiceImpl) GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error) {
        widget, err := s.widgetStore.GetWidgetByID(ctx, id)
        if err != nil {
            if errors.Is(err, storage.ErrNotFound) {
                // Optional: return a specific service-level error
                return nil, fmt.Errorf("widget %d not found: %w", id, err)
            }
            return nil, fmt.Errorf("failed to get widget: %w", err)
        }
        // Add business logic here if needed
        return widget, nil
    }

    func (s *widgetServiceImpl) ListWidgets(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) (pagination.PaginatedResponse[domain.Widget], error) {
        widgets, total, err := s.widgetStore.ListWidgets(ctx, params)
        if err != nil {
            return pagination.PaginatedResponse[domain.Widget]{}, fmt.Errorf("failed to list widgets: %w", err)
        }
        return pagination.NewPaginatedResponse(widgets, total, params.Page, params.PerPage), nil
    }

    // Implement the generic List method
    func (s *widgetServiceImpl) List(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) (pagination.PaginatedResponse[domain.Widget], error) {
        return s.ListWidgets(ctx, params)
    }


    // Implement CreateWidget, UpdateWidget, DeleteWidget...
    func (s *widgetServiceImpl) CreateWidget(ctx context.Context, req CreateWidgetRequest) (*domain.Widget, error) {
         // 1. Validation (e.g., using validator library on req)
         // 2. Map req to domain.Widget
         // 3. Call s.widgetStore.CreateWidget
         // 4. Handle errors
         // 5. Maybe fetch the created widget by ID to return it fully populated
         panic("implement me")
     }

     func (s *widgetServiceImpl) DeleteWidget(ctx context.Context, id uint64) error {
         // Optional: Add business logic check before deleting
         err := s.widgetStore.DeleteWidget(ctx, id)
         if err != nil {
             // Handle ErrNotFound etc.
             return fmt.Errorf("failed to delete widget %d: %w", id, err)
         }
         return nil
     }
    ```

6.  **Implement Handler (`internal/handler`)**
    *   Create `internal/handler/widget_handler.go`.
    *   Define the `WidgetHandler` struct embedding the `WidgetService` dependency.
    *   Add a constructor `NewWidgetHandler(service service.WidgetService) *WidgetHandler`.
    *   Implement handler functions (`GetWidgetByID`, `ListWidgets`, `CreateWidget`, etc.) for each endpoint.
        *   Parse request data (URL params with `chi.URLParam`, query params with `url.Query()`, JSON body with `json.NewDecoder`).
        *   Call the corresponding `WidgetService` method.
        *   Handle errors from the service, mapping them to appropriate HTTP status codes (`http.StatusNotFound`, `http.StatusBadRequest`, `http.StatusInternalServerError`).
        *   Write the success response (status code, headers, JSON body using `json.NewEncoder`).
    *   Add a `RegisterWidgetRoutes(r chi.Router, listHandler http.HandlerFunc)` method.
    ```go
    // internal/handler/widget_handler.go
    package handler

    import (
        "encoding/json"
        "errors"
        "fmt"
        "net/http"
        "strconv"

        "github.com/go-chi/chi/v5"
        // ... other imports: service, storage (for error check), domain (maybe)
    )

    type WidgetHandler struct {
        widgetService service.WidgetService
    }

    func NewWidgetHandler(service service.WidgetService) *WidgetHandler {
        return &WidgetHandler{widgetService: service}
    }

    // listHandler is created by MakeListHandler factory
    func (h *WidgetHandler) RegisterWidgetRoutes(r chi.Router, listHandler http.HandlerFunc) {
        r.MethodFunc(http.MethodGet, "/", listHandler) // Use generic handler for listing
        r.MethodFunc(http.MethodPost, "/", h.CreateWidget)
        r.MethodFunc(http.MethodGet, "/{widgetID}", h.GetWidgetByID)
        // r.MethodFunc(http.MethodPut, "/{widgetID}", h.UpdateWidget)
        r.MethodFunc(http.MethodDelete, "/{widgetID}", h.DeleteWidget)
    }

    func (h *WidgetHandler) GetWidgetByID(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        idStr := chi.URLParam(r, "widgetID")
        id, err := strconv.ParseUint(idStr, 10, 64)
        if err != nil {
            http.Error(w, "Invalid widget ID", http.StatusBadRequest)
            return
        }

        widget, err := h.widgetService.GetWidgetByID(ctx, id)
        if err != nil {
            if errors.Is(err, storage.ErrNotFound) { // Check underlying error if wrapped
                http.Error(w, err.Error(), http.StatusNotFound)
            } else {
                // Log internal error
                fmt.Printf("Internal error getting widget %d: %v\n", id, err)
                http.Error(w, "Internal Server Error", http.StatusInternalServerError)
            }
            return
        }

        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(http.StatusOK)
        json.NewEncoder(w).Encode(widget) // Handle potential encoding error
    }

    func (h *WidgetHandler) CreateWidget(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        var req service.CreateWidgetRequest // Use the service request struct

        // Decode JSON body
        if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
             http.Error(w, "Invalid request body", http.StatusBadRequest)
             return
        }
        defer r.Body.Close()

         // Add validation here using a library if desired

        widget, err := h.widgetService.CreateWidget(ctx, req)
        if err != nil {
             // Handle validation errors (400/422), other service errors (500)
             fmt.Printf("Internal error creating widget: %v\n", err) // Log
             http.Error(w, "Failed to create widget", http.StatusInternalServerError)
             return
        }

         w.Header().Set("Content-Type", "application/json")
         w.WriteHeader(http.StatusCreated) // 201 Created
         json.NewEncoder(w).Encode(widget)
     }

    // Implement UpdateWidget, DeleteWidget handlers...
     func (h *WidgetHandler) DeleteWidget(w http.ResponseWriter, r *http.Request) {
         ctx := r.Context()
         idStr := chi.URLParam(r, "widgetID")
         id, err := strconv.ParseUint(idStr, 10, 64)
         if err != nil {
             http.Error(w, "Invalid widget ID", http.StatusBadRequest)
             return
         }

         err = h.widgetService.DeleteWidget(ctx, id)
         if err != nil {
             if errors.Is(err, storage.ErrNotFound) {
                 http.Error(w, err.Error(), http.StatusNotFound)
             } else {
                 fmt.Printf("Internal error deleting widget %d: %v\n", id, err) // Log
                 http.Error(w, "Failed to delete widget", http.StatusInternalServerError)
             }
             return
         }

         w.WriteHeader(http.StatusNoContent) // 204 No Content
     }
    ```

7.  **Wire Dependencies (`cmd/server/main.go`)**
    *   In the `main` function:
        *   Instantiate the `mysqlWidgetStore`.
        *   Instantiate the `widgetServiceImpl`, injecting the store.
        *   Cast the `widgetService` to `service.ListService[domain.Widget, domain.WidgetFilters]` for the generic handler.
        *   Pass the `widgetService` and the cast `ListService` to `handler.SetupRoutes`.
    ```go
    // cmd/server/main.go
    func main() {
        // ... (LoadConfig, NewDBConnection)

        // 3. Initialize Storage Layer
        itemStore := mysql.NewMySQLItemStore(db)
        widgetStore := mysql.NewMySQLWidgetStore(db) // <-- Add Widget Store
        // ... other stores

        // 4. Initialize Service Layer
        itemService := service.NewItemService(itemStore)
        itemListService := itemService.(service.ListService[domain.Item, domain.ItemFilters])

        widgetService := service.NewWidgetService(widgetStore) // <-- Add Widget Service
        widgetListService := widgetService.(service.ListService[domain.Widget, domain.WidgetFilters]) // <-- Cast for list handler

        // ... other services

        // 5. Setup Router & Handlers
        router := handler.SetupRoutes(
            itemService, itemListService,
            widgetService, widgetListService, // <-- Pass widget services
            /* other services... */
        )

        // ... (Start Server, Graceful Shutdown)
    }
    ```

8.  **Register Routes (`internal/handler/routes.go`)**
    *   Modify `SetupRoutes` to accept the `WidgetService` and the cast `ListService`.
    *   Instantiate the `WidgetHandler`.
    *   Create the specific list handler using `service.MakeListHandler(widgetListService)`.
    *   Create a new route group (e.g., `/v1/widgets`) and register the widget routes using `widgetHandler.RegisterWidgetRoutes`.
    ```go
    // internal/handler/routes.go
    package handler

    import (
        // ... imports
        "github.com/yourusername/crafting_api/internal/domain" // Import domain for generics
    )

    func SetupRoutes(
        itemService service.ItemService,
        itemListService service.ListService[domain.Item, domain.ItemFilters],

        widgetService service.WidgetService, // <-- Add WidgetService param
        widgetListService service.ListService[domain.Widget, domain.WidgetFilters], // <-- Add specific ListService

        // Add other services as needed...
    ) http.Handler {
        r := chi.NewRouter()
        // ... (Middleware)

        r.Route("/v1", func(r chi.Router) {
            // --- Item Routes ---
            // ... (item handler setup)

            // --- Widget Routes ---                          // <-- Add Widget routes
            widgetHandler := NewWidgetHandler(widgetService)
            widgetListHandler := service.MakeListHandler(widgetListService) // <-- Create specific list handler
            r.Route("/widgets", func(r chi.Router) {
                widgetHandler.RegisterWidgetRoutes(r, widgetListHandler)
            })

            // --- Other resource routes ---
        })

        return r
    }

    ```

9.  **Test!**
    *   Run the application (`go run ./cmd/server/main.go`).
    *   Use `curl` or a tool like Postman/Insomnia to test your new endpoints:
        *   `POST /v1/widgets` (with a JSON body)
        *   `GET /v1/widgets`
        *   `GET /v1/widgets?name=...`
        *   `GET /v1/widgets/{id}` (use an ID from the POST response)
        *   `PUT /v1/widgets/{id}` (with a JSON body)
        *   `DELETE /v1/widgets/{id}`

This detailed process ensures that new resources are added consistently, following the established architecture and patterns.