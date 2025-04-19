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
        // Assuming widgets also have slugs like items
        Slug        string         `db:"slug" json:"slug"`
        Description sql.NullString `db:"description" json:"description,omitempty"`
        CreatedAt   time.Time      `db:"created_at" json:"created_at"`
        UpdatedAt   time.Time      `db:"updated_at" json:"updated_at"`
        // ... other fields
    }

    // Define filter struct for listing widgets
    type WidgetFilters struct {
        Name *string `schema:"name"`
        Slug *string `schema:"slug"` // Example filter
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
    *   Implement the `WidgetStore` interface methods using `sqlx` and `squirrel`.
    *   Add a constructor `NewMySQLWidgetStore(db *sqlx.DB) storage.WidgetStore`.
    *   Use `storage.ErrNotFound` and `storage.ErrDuplicateEntry`.
    ```go
    // internal/storage/mysql/widget_store.go
    package mysql

    import (
        "context"
        "database/sql"
        "errors"
        "fmt"
        "strings"
        "time"

        sq "github.com/Masterminds/squirrel"
        "github.com/go-sql-driver/mysql" // For MySQL error check
        "github.com/jmoiron/sqlx"
        "github.com/yourusername/crafting_api/internal/app/pagination"
        "github.com/yourusername/crafting_api/internal/domain"
        "github.com/yourusername/crafting_api/internal/storage"
    )

    var _ storage.WidgetStore = (*mysqlWidgetStore)(nil) // Compile-time check

    type mysqlWidgetStore struct { db *sqlx.DB }

    func NewMySQLWidgetStore(db *sqlx.DB) storage.WidgetStore {
        return &mysqlWidgetStore{db: db}
    }

    func (s *mysqlWidgetStore) CreateWidget(ctx context.Context, widget *domain.Widget) error {
        now := time.Now()
        widget.CreatedAt = now
        widget.UpdatedAt = now
        query := `INSERT INTO widgets (name, slug, description, created_at, updated_at /* other fields... */)
                  VALUES (:name, :slug, :description, :created_at, :updated_at /* :other_fields... */)`
        res, err := s.db.NamedExecContext(ctx, query, widget)
        if err != nil {
            var mysqlErr *mysql.MySQLError
            if errors.As(err, &mysqlErr) && mysqlErr.Number == 1062 { // Check for duplicate key error
                // You could parse mysqlErr.Message to determine which key caused the error (name vs slug)
                return fmt.Errorf("widget creation failed: %w: %s", storage.ErrDuplicateEntry, err.Error())
            }
            return fmt.Errorf("error creating widget: %w", err)
        }
        id, err := res.LastInsertId()
        if err != nil {
            return fmt.Errorf("error getting last insert ID for widget: %w", err)
        }
        widget.ID = uint64(id) // Populate the ID back into the struct
        return nil
    }

    func (s *mysqlWidgetStore) GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error) {
        query := "SELECT id, name, slug, description, created_at, updated_at FROM widgets WHERE id = ?" // Select all fields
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

     func (s *mysqlWidgetStore) UpdateWidget(ctx context.Context, widget *domain.Widget) error {
        widget.UpdatedAt = time.Now() // Ensure UpdatedAt is set
        query := `UPDATE widgets SET
                    name = :name,
                    slug = :slug,
                    description = :description,
                    updated_at = :updated_at
                    /* other fields... */
                  WHERE id = :id`
        res, err := s.db.NamedExecContext(ctx, query, widget)
        if err != nil {
            var mysqlErr *mysql.MySQLError
            if errors.As(err, &mysqlErr) && mysqlErr.Number == 1062 { // Check for duplicate key error on update
                 return fmt.Errorf("widget update failed: %w: %s", storage.ErrDuplicateEntry, err.Error())
            }
            return fmt.Errorf("error updating widget %d: %w", widget.ID, err)
        }
        rowsAffected, err := res.RowsAffected()
        if err != nil {
            // Log the error but the update might have succeeded
            fmt.Printf("Warning: error checking rows affected for widget %d: %v\n", widget.ID, err)
        }
        // If RowsAffected is 0, it means the WHERE clause (id = :id) didn't match any rows.
        if rowsAffected == 0 {
            return storage.ErrNotFound // Treat as Not Found because the ID didn't exist to be updated
        }
        return nil
    }

    func (s *mysqlWidgetStore) DeleteWidget(ctx context.Context, id uint64) error {
        query := "DELETE FROM widgets WHERE id = ?"
        res, err := s.db.ExecContext(ctx, query, id)
        if err != nil {
            // Consider checking for foreign key constraint errors if applicable
            return fmt.Errorf("error deleting widget %d: %w", id, err)
        }
        rowsAffected, err := res.RowsAffected()
        if err != nil {
             fmt.Printf("Warning: error checking rows affected for widget %d: %v\n", id, err)
        }
        if rowsAffected == 0 {
            return storage.ErrNotFound // ID didn't exist
        }
        return nil
    }

    func (s *mysqlWidgetStore) ListWidgets(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) ([]domain.Widget, int64, error) {
        psql := sq.StatementBuilder.PlaceholderFormat(sq.Question)
        selectBuilder := psql.Select( "id", "name", "slug", "description", "created_at", "updated_at" ).From("widgets")
        countBuilder := psql.Select("COUNT(*)").From("widgets")

        // Apply Filters (Example)
        if params.Filters.Name != nil && *params.Filters.Name != "" {
            namePattern := "%" + *params.Filters.Name + "%"
            selectBuilder = selectBuilder.Where(sq.Like{"name": namePattern})
            countBuilder = countBuilder.Where(sq.Like{"name": namePattern})
        }
        if params.Filters.Slug != nil && *params.Filters.Slug != "" {
             selectBuilder = selectBuilder.Where(sq.Eq{"slug": *params.Filters.Slug})
             countBuilder = countBuilder.Where(sq.Eq{"slug": *params.Filters.Slug})
        }

        // Get total count
        countQuery, countArgs, err := countBuilder.ToSql()
        if err != nil { return nil, 0, fmt.Errorf("error building count query for widgets: %w", err) }
        var total int64
        err = s.db.GetContext(ctx, &total, countQuery, countArgs...)
        if err != nil { return nil, 0, fmt.Errorf("error executing count query for widgets: %w", err) }
        if total == 0 { return []domain.Widget{}, 0, nil }

        // Apply Sorting (Example)
        sortField := "created_at"; sortOrder := "DESC"
        if params.Sort != "" {
            parts := strings.Split(params.Sort, "_")
            if len(parts) == 2 {
                // Basic validation - expand this check in real code
                allowedSortFields := map[string]bool{"name": true, "slug": true, "created_at": true}
                if allowedSortFields[parts[0]] {
                    sortField = parts[0]
                    order := strings.ToLower(parts[1])
                    if order == "asc" { sortOrder = "ASC" } else if order == "desc" { sortOrder = "DESC" }
                }
            }
        }
        selectBuilder = selectBuilder.OrderBy(fmt.Sprintf("%s %s", sortField, sortOrder))

        // Apply Pagination
        offset := uint64((params.Page - 1) * params.PerPage)
        selectBuilder = selectBuilder.Limit(uint64(params.PerPage)).Offset(offset)
        itemsQuery, itemsArgs, err := selectBuilder.ToSql()
        if err != nil { return nil, 0, fmt.Errorf("error building select query for widgets: %w", err) }

        // Execute query
        widgets := []domain.Widget{}
        err = s.db.SelectContext(ctx, &widgets, itemsQuery, itemsArgs...)
        if err != nil { return nil, 0, fmt.Errorf("error executing select query for widgets: %w", err) }

        return widgets, total, nil
    }
    ```

4.  **Define Service Interface (`internal/service`)**
    *   Create `internal/service/widget_service.go`.
    *   Define the `WidgetService` interface. Define request structs (e.g., `CreateWidgetRequest`).
    ```go
    // internal/service/widget_service.go
    package service

    import (
        "context"
        "database/sql" // For NullString in request/response if needed
        "github.com/yourusername/crafting_api/internal/app/pagination"
        "github.com/yourusername/crafting_api/internal/domain"
    )

    // Request struct for Create
    type CreateWidgetRequest struct {
        Name        string         `json:"name" validate:"required,min=3"` // Example validation tags
        Description sql.NullString `json:"description"`
        // Don't include Slug, ID, Timestamps - they are generated
    }

    // Request struct for Update - use pointers for optional fields
    type UpdateWidgetRequest struct {
        Name        *string        `json:"name" validate:"omitempty,min=3"`
        Description sql.NullString `json:"description"` // NullString handles nullability
    }

    type WidgetService interface {
        CreateWidget(ctx context.Context, req CreateWidgetRequest) (*domain.Widget, error)
        GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error)
        UpdateWidget(ctx context.Context, id uint64, req UpdateWidgetRequest) (*domain.Widget, error)
        DeleteWidget(ctx context.Context, id uint64) error
        ListWidgets(ctx context.Context, params pagination.ListParams[domain.WidgetFilters]) (pagination.PaginatedResponse[domain.Widget], error)
    }
    ```

5.  **Implement Service (`internal/service`)**
    *   Create `internal/service/widget_service_impl.go`.
    *   Define the `widgetServiceImpl` struct, embedding the `WidgetStore`.
    *   Implement the `WidgetService` interface. Add validation (placeholder), slug generation, error handling, etc.
    *   Ensure the implementation also satisfies `ListService[domain.Widget, domain.WidgetFilters]`.
    ```go
    // internal/service/widget_service_impl.go
    package service

    import (
        "context"
        "errors"
        "fmt"
        "regexp"
        "strings"

        "github.com/yourusername/crafting_api/internal/app/pagination"
        "github.com/yourusername/crafting_api/internal/domain"
        "github.com/yourusername/crafting_api/internal/storage"
    )

    var _ WidgetService = (*widgetServiceImpl)(nil)                               // Compile-time check
    var _ ListService[domain.Widget, domain.WidgetFilters] = (*widgetServiceImpl)(nil) // Compile-time check for generics

    type widgetServiceImpl struct {
        widgetStore storage.WidgetStore
    }

    func NewWidgetService(store storage.WidgetStore) WidgetService {
        return &widgetServiceImpl{widgetStore: store}
    }

    // --- Slug Generation Helper (copy or adapt from Item service) ---
    var (
        widgetNonAlphanumericRegex = regexp.MustCompile(`[^a-z0-9]+`)
        widgetWhitespaceRegex      = regexp.MustCompile(`\s+`)
    )
    func generateWidgetSlug(name string) string {
        slug := strings.ToLower(name)
        slug = widgetWhitespaceRegex.ReplaceAllString(slug, "-")
        slug = widgetNonAlphanumericRegex.ReplaceAllString(slug, "")
        slug = strings.Trim(slug, "-")
        // Add uniqueness check/suffix if needed by querying storage
        return slug
    }

    func (s *widgetServiceImpl) CreateWidget(ctx context.Context, req CreateWidgetRequest) (*domain.Widget, error) {
         // TODO: Add validation for req (e.g., using go-playground/validator)
         // if err := validate.Struct(req); err != nil { return nil, err } // Example

        slug := generateWidgetSlug(req.Name)
        newWidget := &domain.Widget{
            Name:        req.Name,
            Slug:        slug, // Set generated slug
            Description: req.Description,
            // Timestamps are set by storage layer or DB
        }

        err := s.widgetStore.CreateWidget(ctx, newWidget)
        if err != nil {
            if errors.Is(err, storage.ErrDuplicateEntry) {
                // Could potentially return a more specific validation error here
                return nil, fmt.Errorf("failed to create widget: resource conflict: %w", err)
            }
            return nil, fmt.Errorf("failed to store new widget: %w", err)
        }
        // ID should be populated by the storage layer
        if newWidget.ID == 0 {
            return nil, errors.New("storage layer did not populate ID after widget creation")
        }

        // Fetch the full record to get DB-generated timestamps etc.
        createdWidget, err := s.widgetStore.GetWidgetByID(ctx, newWidget.ID)
        if err != nil {
            fmt.Printf("WARNING: Failed to fetch widget %d immediately after creation: %v\n", newWidget.ID, err)
            // Return the widget with the info we have (ID is crucial)
            return newWidget, nil
        }
        return createdWidget, nil
    }

    func (s *widgetServiceImpl) GetWidgetByID(ctx context.Context, id uint64) (*domain.Widget, error) {
        widget, err := s.widgetStore.GetWidgetByID(ctx, id)
        if err != nil {
            if errors.Is(err, storage.ErrNotFound) {
                // Wrap for context, keep ErrNotFound checkable
                return nil, fmt.Errorf("widget with id %d not found: %w", id, err)
            }
            return nil, fmt.Errorf("failed to get widget: %w", err)
        }
        return widget, nil
    }

     func (s *widgetServiceImpl) UpdateWidget(ctx context.Context, id uint64, req UpdateWidgetRequest) (*domain.Widget, error) {
         // TODO: Add validation for req

        existingWidget, err := s.widgetStore.GetWidgetByID(ctx, id)
        if err != nil {
             // Handles ErrNotFound already (wrapped)
             return nil, fmt.Errorf("cannot update widget: %w", err)
         }

        // Apply changes from request
        updated := false
        if req.Name != nil && *req.Name != existingWidget.Name {
            existingWidget.Name = *req.Name
            existingWidget.Slug = generateWidgetSlug(existingWidget.Name) // Regenerate slug
            updated = true
        }
        // Compare sql.NullString directly - it handles Valid flag comparison
        if req.Description != existingWidget.Description {
            existingWidget.Description = req.Description
            updated = true
        }

        // Only update if something actually changed
        if !updated {
            return existingWidget, nil // Return existing if no changes applied
        }

        // Timestamps are handled by storage layer or DB

        // Store the updated widget
        err = s.widgetStore.UpdateWidget(ctx, existingWidget)
        if err != nil {
            if errors.Is(err, storage.ErrDuplicateEntry) {
                return nil, fmt.Errorf("failed to update widget: resource conflict: %w", err)
            }
            if errors.Is(err, storage.ErrNotFound) {
                 // This indicates a potential race condition or DB issue if GetByID succeeded before
                 fmt.Printf("Error: widget %d found but failed to update (not found): %v\n", id, err)
                 return nil, fmt.Errorf("failed to update widget due to inconsistency: %w", err)
            }
            return nil, fmt.Errorf("failed to store updated widget: %w", err)
        }

         // Fetch the updated record again to get fresh timestamps etc.
         updatedWidget, fetchErr := s.widgetStore.GetWidgetByID(ctx, id)
         if fetchErr != nil {
              fmt.Printf("WARNING: Failed to fetch widget %d immediately after update: %v\n", id, fetchErr)
              // Return the widget with changes applied, even if fetch failed
              return existingWidget, nil
         }
        return updatedWidget, nil
    }

    func (s *widgetServiceImpl) DeleteWidget(ctx context.Context, id uint64) error {
        // Add any business logic checks here (e.g., can this widget be deleted?)
        err := s.widgetStore.DeleteWidget(ctx, id)
        if err != nil {
            if errors.Is(err, storage.ErrNotFound) {
                 // Wrap for context
                return fmt.Errorf("cannot delete widget: %w", err)
            }
            return fmt.Errorf("failed to delete widget: %w", err)
        }
        return nil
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
    ```

6.  **Implement Handler (`internal/handler`)**
    *   Create `internal/handler/widget_handler.go`.
    *   Define the `WidgetHandler` struct embedding the `WidgetService`.
    *   Implement handler functions (`GetWidgetByID`, `ListWidgets`, `CreateWidget`, etc.).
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
        "github.com/yourusername/crafting_api/internal/service"
        "github.com/yourusername/crafting_api/internal/storage" // For error checking
    )

    type WidgetHandler struct {
        widgetService service.WidgetService
    }

    func NewWidgetHandler(service service.WidgetService) *WidgetHandler {
        return &WidgetHandler{widgetService: service}
    }

    // listHandler is created by MakeListHandler factory in routes.go
    func (h *WidgetHandler) RegisterWidgetRoutes(r chi.Router, listHandler http.HandlerFunc) {
        r.MethodFunc(http.MethodGet, "/", listHandler) // Use generic handler for listing
        r.MethodFunc(http.MethodPost, "/", h.CreateWidget)
        r.MethodFunc(http.MethodGet, "/{widgetID}", h.GetWidgetByID)
        r.MethodFunc(http.MethodPut, "/{widgetID}", h.UpdateWidget)
        r.MethodFunc(http.MethodDelete, "/{widgetID}", h.DeleteWidget)
    }

    func (h *WidgetHandler) CreateWidget(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        var req service.CreateWidgetRequest // Use the service request struct

        if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
             http.Error(w, "Invalid request body: "+err.Error(), http.StatusBadRequest)
             return
        }
        defer r.Body.Close()

         // TODO: Add validation call here (e.g., using validator library)
         // if err := validate.StructCtx(ctx, req); err != nil { http.Error(w, err.Error(), http.StatusUnprocessableEntity); return }

        newWidget, err := h.widgetService.CreateWidget(ctx, req)
        if err != nil {
             // Check for specific errors returned by the service
             if errors.Is(err, storage.ErrDuplicateEntry) { // Check underlying error type if service wraps it
                 http.Error(w, "Failed to create widget: resource conflict.", http.StatusConflict) // 409 Conflict
             // } else if validationError(err) { // Hypothetical check for validation errors
             //    http.Error(w, err.Error(), http.StatusUnprocessableEntity) // 422
             } else {
                 fmt.Printf("Internal error creating widget: %v\n", err) // Log internal errors
                 http.Error(w, "Failed to create widget", http.StatusInternalServerError)
             }
             return
        }

         w.Header().Set("Content-Type", "application/json")
         w.WriteHeader(http.StatusCreated) // 201 Created
         if err := json.NewEncoder(w).Encode(newWidget); err != nil {
            // Log encoding error, response already started
             fmt.Printf("Error encoding JSON for created widget %d: %v\n", newWidget.ID, err)
         }
     }

    func (h *WidgetHandler) GetWidgetByID(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        idStr := chi.URLParam(r, "widgetID")
        id, err := strconv.ParseUint(idStr, 10, 64)
        if err != nil {
            http.Error(w, "Invalid widget ID format", http.StatusBadRequest)
            return
        }

        widget, err := h.widgetService.GetWidgetByID(ctx, id)
        if err != nil {
            if errors.Is(err, storage.ErrNotFound) { // Check if the error (or wrapped error) is ErrNotFound
                http.Error(w, err.Error(), http.StatusNotFound) // Use service error message
            } else {
                fmt.Printf("Internal error getting widget %d: %v\n", id, err) // Log internal errors
                http.Error(w, "Internal Server Error", http.StatusInternalServerError)
            }
            return
        }

        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(http.StatusOK)
        if err := json.NewEncoder(w).Encode(widget); err != nil {
             fmt.Printf("Error encoding JSON for widget %d: %v\n", id, err)
        }
    }

    func (h *WidgetHandler) UpdateWidget(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        idStr := chi.URLParam(r, "widgetID")
        id, err := strconv.ParseUint(idStr, 10, 64)
        if err != nil {
            http.Error(w, "Invalid widget ID format", http.StatusBadRequest)
            return
        }

        var req service.UpdateWidgetRequest // Use Update request struct
        if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
            http.Error(w, "Invalid request body: "+err.Error(), http.StatusBadRequest)
            return
        }
        defer r.Body.Close()

         // TODO: Add validation call here

        updatedWidget, err := h.widgetService.UpdateWidget(ctx, id, req)
        if err != nil {
             if errors.Is(err, storage.ErrNotFound) {
                 http.Error(w, "Widget not found", http.StatusNotFound)
             } else if errors.Is(err, storage.ErrDuplicateEntry) {
                  http.Error(w, "Failed to update widget: resource conflict.", http.StatusConflict)
             // } else if validationError(err) {
             //     http.Error(w, err.Error(), http.StatusUnprocessableEntity)
             } else {
                 fmt.Printf("Internal error updating widget %d: %v\n", id, err)
                 http.Error(w, "Failed to update widget", http.StatusInternalServerError)
             }
             return
        }

        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(http.StatusOK) // 200 OK for update
        if err := json.NewEncoder(w).Encode(updatedWidget); err != nil {
             fmt.Printf("Error encoding JSON for updated widget %d: %v\n", id, err)
        }
     }


     func (h *WidgetHandler) DeleteWidget(w http.ResponseWriter, r *http.Request) {
         ctx := r.Context()
         idStr := chi.URLParam(r, "widgetID")
         id, err := strconv.ParseUint(idStr, 10, 64)
         if err != nil {
             http.Error(w, "Invalid widget ID format", http.StatusBadRequest)
             return
         }

         err = h.widgetService.DeleteWidget(ctx, id)
         if err != nil {
             if errors.Is(err, storage.ErrNotFound) {
                 http.Error(w, "Widget not found", http.StatusNotFound)
             } else {
                 fmt.Printf("Internal error deleting widget %d: %v\n", id, err)
                 // Consider specific handling for FK constraint errors if needed
                 http.Error(w, "Failed to delete widget", http.StatusInternalServerError)
             }
             return
         }

         w.WriteHeader(http.StatusNoContent) // 204 No Content on successful delete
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
        "net/http" // Make sure http is imported
        "time"     // Make sure time is imported
        "github.com/go-chi/chi/v5" // Make sure chi is imported
        "github.com/go-chi/chi/v5/middleware" // Make sure middleware is imported
        "github.com/yourusername/crafting_api/internal/domain" // Import domain for generics
        "github.com/yourusername/crafting_api/internal/service" // Import service
    )

    func SetupRoutes(
        itemService service.ItemService,
        itemListService service.ListService[domain.Item, domain.ItemFilters],

        widgetService service.WidgetService, // <-- Add WidgetService param
        widgetListService service.ListService[domain.Widget, domain.WidgetFilters], // <-- Add specific ListService

        // Add other services as needed...
    ) http.Handler {
        r := chi.NewRouter()

        // Middleware
        r.Use(middleware.Logger)
        r.Use(middleware.Recoverer)
        r.Use(middleware.Timeout(60 * time.Second)) // Example timeout
        // Add CORS, Auth middleware later

        // Health Check
        r.Get("/health", func(w http.ResponseWriter, r *http.Request) {
             w.WriteHeader(http.StatusOK)
             fmt.Fprintln(w, "OK") // Ensure fmt is imported or use w.Write([]byte("OK\n"))
        })


        r.Route("/v1", func(r chi.Router) {
            // --- Item Routes ---
            itemHandler := NewItemHandler(itemService)
            itemListHandler := service.MakeListHandler(itemListService)
            r.Route("/items", func(r chi.Router) {
                itemHandler.RegisterItemRoutes(r, itemListHandler)
            })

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

This detailed process ensures that new resources are added consistently, following the established architecture and patterns. Remember to adapt field names (`slug`, etc.) and logic specific to your `Widget` resource.