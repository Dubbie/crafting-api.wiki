# Project Directory Structure

This project follows a standard Go project layout to organize code logically.

crafting_api/  
├── cmd/ # Application entry points (main packages)  
│ └── server/ # Main package for the API server  
│ └── main.go # Server startup, DI wiring, graceful shutdown  
├── internal/ # Private application code (not importable by other projects)  
│ ├── app/ # Application-specific reusable components (non-core-domain)  
│ │ └── pagination/ # Generic pagination/listing logic  
│ │ └── pagination.go  
│ ├── config/ # Configuration loading and struct  
│ │ └── config.go  
│ ├── domain/ # Core domain models/structs (e.g., Item, Recipe)  
│ │ ├── item.go  
│ │ └── ... # recipe.go, crafting_method.go, etc.  
│ ├── handler/ # HTTP Handlers (request/response handling)  
│ │ ├── item_handler.go  
│ │ ├── routes.go # Router setup (chi), middleware registration  
│ │ └── ... # recipe_handler.go, etc.  
│ ├── platform/ # Platform-level/infrastructure concerns  
│ │ └── database/ # Database connection setup  
│ │ └── database.go  
│ ├── service/ # Business logic layer  
│ │ ├── item_service.go # Interface definition for Item service  
│ │ ├── item_service_impl.go # Implementation of Item service  
│ │ ├── list_service.go # Generic ListService interface and handler factory  
│ │ └── ... # recipe_service.go, etc.  
│ └── storage/ # Data persistence layer  
│ ├── errors.go # Custom storage-level errors (e.g., ErrNotFound)  
│ ├── item_storage.go # Interface definition for Item storage  
│ ├── mysql/ # MySQL implementation of storage interfaces  
│ │ └── item_store.go # MySQL implementation for Items  
│ │ └── ... # recipe_store.go, etc.  
│ └── ... # Other storage interfaces (if needed)  
├── migrations/ # Database migration files (.sql)  
│ ├── 000001_....up.sql  
│ └── 000001_....down.sql  
├── pkg/ # (Optional) Public library code (importable by other projects)  
├── go.mod # Go module definition  
├── go.sum # Dependency checksums  
├── .env # Local environment variables (ignored by Git)  
├── .env.example # Example environment variables  
└── .gitignore # Files/directories ignored by Git  

## Key Directory Explanations

*   **`cmd/server`**: Contains the `main` function. Responsible for initializing all components (config, DB, storage, services, handlers), wiring them together (dependency injection), and starting the HTTP server.
*   **`internal`**: The heart of your application. Code here cannot be imported by external Go projects, enforcing encapsulation of your core logic.
    *   **`internal/app`**: Holds application-level, reusable components that aren't strictly core domain logic but support the application's function (like our generic pagination helpers).
    *   **`internal/config`**: Handles loading and accessing configuration.
    *   **`internal/domain`**: Defines the core data structures (structs) that represent the entities your application works with (e.g., `Item`, `Recipe`). These often map closely to database tables but represent the *application's* view of the data.
    *   **`internal/handler`**: Contains HTTP handlers. They translate HTTP requests into calls to the Service layer and format Service responses back into HTTP responses. Uses the `chi` router. `routes.go` specifically sets up the routing table.
    *   **`internal/platform`**: Code related to specific external systems or infrastructure, like database connection management.
    *   **`internal/service`**: Implements the business logic. Orchestrates operations, enforces rules, and uses the Storage layer for data persistence. Defines service interfaces.
    *   **`internal/storage`**: Defines interfaces for data access (`ItemStore`) and provides concrete implementations (`internal/storage/mysql`). Handles all direct database interactions.
*   **`migrations`**: Stores timestamped SQL files for database schema changes, managed by `golang-migrate`.
*   **`pkg`**: (Currently unused) If you had code you intended to be reusable as a library by *other* Go projects, it would go here. For internal-only applications, `internal/` is often sufficient.