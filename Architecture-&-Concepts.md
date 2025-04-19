      
# Architecture & Concepts

This page explains the core architectural patterns and concepts employed in this project. Understanding these is key to contributing effectively.

## Layered Architecture

The application follows a classic layered architecture to separate concerns:

*   **Handler Layer (`internal/handler`):**
    *   **Responsibility:** Handles incoming HTTP requests and outgoing HTTP responses. Parses request data (URL parameters, query strings, JSON bodies), validates basic structure, calls the appropriate Service method, and formats the Service's response (or error) into an HTTP response (status code, headers, JSON body).
    *   **Dependencies:** Depends on the Service layer. Interacts directly with the web framework (`chi`).
    *   **Why?** Isolates HTTP-specific logic. Allows changing the web framework with minimal impact on business logic.

*   **Service Layer (`internal/service`):**
    *   **Responsibility:** Contains the core business logic and orchestration. Validates business rules, coordinates interactions between different domain models (if necessary), calls Storage methods to fetch or persist data, and performs calculations.
    *   **Dependencies:** Depends on the Storage layer interfaces (and potentially other Services).
    *   **Why?** Encapsulates business rules, making them reusable and testable independently of HTTP or database details.

*   **Storage Layer (`internal/storage`):**
    *   **Responsibility:** Handles data persistence and retrieval. Defines interfaces for data access operations (e.g., `ItemStore`). Concrete implementations (`internal/storage/mysql`) contain the actual database interaction logic (SQL queries using `sqlx` and `squirrel`).
    *   **Dependencies:** The interface has no dependencies on other layers. The implementation depends on database drivers (`sqlx`, `mysql`) and potentially query builders (`squirrel`).
    *   **Why?** Abstracts away the database details. Allows changing the database backend (e.g., to PostgreSQL) by simply creating a new implementation of the storage interface without affecting the Service or Handler layers. Enables easier testing by mocking the storage interface.

**Flow:** HTTP Request -> Handler -> Service -> Storage -> Database -> Storage -> Service -> Handler -> HTTP Response

## Dependency Injection (DI) & Interfaces

*   **Interfaces:** We define interfaces for the Service and Storage layers (e.g., `service.ItemService`, `storage.ItemStore`). Interfaces specify *what* a component can do (its contract) without exposing *how* it does it.
*   **Dependency Injection:** Instead of components creating their own dependencies (e.g., a Service creating its own Store), dependencies are "injected" from the outside, typically via constructors.
    ```go
    // Service depends on the ItemStore INTERFACE
    type itemServiceImpl struct {
        itemStore storage.ItemStore // Interface type!
    }

    // Constructor function INJECTS a concrete implementation matching the interface
    func NewItemService(itemStore storage.ItemStore) ItemService {
        return &itemServiceImpl{
            itemStore: itemStore,
        }
    }

    // In main.go: Create concrete store, then inject it into the service
    itemStore := mysql.NewMySQLItemStore(db)
    itemService := service.NewItemService(itemStore) // Injection happens here
    ```
*   **Why?**
    *   **Decoupling:** Components depend on abstractions (interfaces), not concrete implementations. This reduces coupling and makes the system more flexible.
    *   **Testability:** Crucial for unit testing. We can easily inject *mock* implementations of dependencies (e.g., a fake `ItemStore`) to test a Service in isolation without needing a real database.
    *   **Maintainability:** Easier to swap implementations or understand component dependencies.
    *   **Avoids Globals:** Prevents the issues associated with global variables (hidden dependencies, testing difficulties, potential concurrency problems).

## Error Handling Strategy

*   **Wrapping Errors:** When an error occurs in a lower layer (e.g., Storage) and is passed up, it should be wrapped with additional context using `fmt.Errorf("...: %w", err)`. This preserves the original error while adding information about where the error occurred in the call stack.
*   **Specific Error Types:** The Storage layer defines common error types like `storage.ErrNotFound`. This allows higher layers (Service, Handler) to check for specific, known error conditions using `errors.Is()`.
*   **Handler Responsibility:** Handlers are responsible for translating internal application errors into appropriate HTTP status codes and user-friendly (or at least safe) response messages.
    *   `storage.ErrNotFound` typically maps to `404 Not Found`.
    *   Validation errors (to be added) map to `400 Bad Request` or `422 Unprocessable Entity`.
    *   Unexpected/unhandled errors map to `500 Internal Server Error`.
*   **Logging vs. Response:** Detailed error information (stack traces, internal state) should be logged internally for debugging, but **not** exposed to the client in the HTTP response, especially for 5xx errors.

## Configuration Management

*   **Viper & `.env`:** Configuration (DB credentials, server port) is loaded from a `.env` file and/or environment variables using the [Viper](https://github.com/spf13/viper) library.
*   **`internal/config`:** The `config.LoadConfig` function handles loading, and the `config.Config` struct defines the expected configuration values.
*   **Why?** Separates configuration from code, improving security (no hardcoded secrets) and flexibility (different settings for dev, staging, prod).

## Database Interaction & Migrations

*   **`sqlx`:** Used on top of the standard `database/sql` package to simplify interactions, especially scanning rows into structs (`db:"..."` tags) and using named parameters in queries.
*   **`squirrel`:** A query builder used in the Storage layer to construct SQL queries dynamically and safely, especially for handling optional filters and pagination. Helps prevent SQL injection vulnerabilities.
*   **Parameterized Queries:** **Crucial for security.** Never use string formatting (`fmt.Sprintf`) to insert user-provided values directly into SQL queries. Always use placeholders (`?` for MySQL with `sqlx`/`squirrel`, or named parameters like `:id` with `sqlx.NamedExec`) – the database driver handles safe escaping.
*   **`sql.Null*` Types:** Used in domain models (`internal/domain`) for database columns that can be `NULL` (e.g., `sql.NullString`, `sql.NullTime`). This correctly differentiates between a zero value (like an empty string `""`) and a `NULL` value from the database.
*   **`golang-migrate`:** Used to manage database schema changes version control.
    *   `migrations/` directory holds `.up.sql` (apply changes) and `.down.sql` (revert changes) files.
    *   Ensures consistent schema across different environments and team members.

## Generic List Handling (Pagination/Filtering/Sorting)

*   **Goal:** Provide a consistent way to list resources with common features (pagination, filtering, sorting) and a standard JSON response structure, without duplicating code for each resource type.
*   **Generics (Go 1.18+):** Used extensively for reusability.
    *   `pagination.PaginatedResponse[T]`: Generic struct for the standard list response format. `T` represents the type of the data items (e.g., `domain.Item`).
    *   `pagination.ListParams[F]`: Generic struct holding base pagination/sort parameters and resource-specific filters. `F` represents the filter struct type (e.g., `domain.ItemFilters`).
    *   `service.ListService[T, F]`: Generic interface defining a `List` method. Services for listable resources implement this.
    *   `service.MakeListHandler[T, F]`: Generic factory function that creates an `http.HandlerFunc` for any resource implementing `ListService`. It handles parsing query parameters (`ParseListParams`) and calling the service's `List` method.
*   **Why?** Promotes DRY (Don't Repeat Yourself) and consistency across all list endpoints.

## Context (`context.Context`)

*   **Purpose:** Carries deadlines, cancellation signals, and other request-scoped values across API boundaries and between processes.
*   **Usage:** Passed as the *first* argument to functions in the Handler, Service, and Storage layers, especially those involving I/O (like database queries) or potentially long-running operations.
*   **Benefits:** Allows for graceful cancellation (e.g., if a client disconnects, the context can be cancelled, potentially stopping long database queries) and request timeouts. `chi` middleware can automatically manage request context timeouts.

    