# Roadmap

This page outlines planned features and areas for future development.

### Core Features 🚧

*   **Items:** ✅ **DONE**
    *   Implement Create, Update, Delete endpoints.
    *   Implement `ListService` for Crafting Methods.
*   **Crafting Methods:** ✅ **DONE**
    *   Implement full CRUD (Model, Storage, Service, Handler, Routes).
    *   Implement `ListService` for Crafting Methods.
*   **Recipes:**
    *   Implement full CRUD (Model, Storage, Service, Handler, Routes).
    *   Handle relationships (Crafting Method, Inputs, Outputs) during Create/Update/Read.
    *   Implement `ListService` for Recipes.
*   **Recipe Inputs / Outputs:**
    *   Determine strategy for managing these (likely within Recipe service/storage during Recipe Create/Update operations, possibly dedicated endpoints if needed).
*   **Crafting Calculator Service:**
    *   Create `service.CalculatorService`.
    *   Inject `ItemService`, `RecipeService` dependencies.
    *   Implement calculation logic (resolve dependencies, sum raw materials).
    *   Define Handler and `POST /v1/calculate` Route. Consider request/response format.
*   **Users & Preferred Recipes:**
    *   Implement Models, Storage, Services, Handlers, and Routes.
    *   Implement Authentication (e.g., JWT middleware).
    *   Implement Authorization (e.g., checking user ownership or roles).
    *   Integrate preferred recipes into Calculator Service.

### Technical Improvements ✨

*   **Enhanced Error Handling:** Implement centralized error handling middleware for consistent JSON error responses. Define more specific application error types.
*   **Input Validation:** Integrate `go-playground/validator` (or similar) for robust validation of request bodies and parameters in Handlers or Services.
*   **Logging:** Integrate a structured logging library (e.g., `slog` (Go 1.21+), `zap`, `logrus`) and replace `fmt.Printf`. Log request details, errors with context, etc.
*   **Testing:**
    *   Write Unit Tests for Service layer methods (mocking Storage).
    *   Write Unit Tests for Handler layer methods (using `net/http/httptest`, mocking Services).
    *   Write Integration Tests (hitting a real test database).
    *   Set up CI (e.g., GitHub Actions) to run tests automatically.
*   **Database Transactions:** Implement transactions in Service/Storage layers for operations modifying multiple tables atomically (e.g., Recipe creation with Inputs/Outputs).
*   **CORS:** Configure CORS middleware (`net/http` or `chi` middleware) if the API needs to be accessed from browser-based frontends on different origins.
*   **API Documentation:** Integrate Swagger/OpenAPI generation (e.g., using annotations and a tool like `swag`).
*   **Dockerization:** Create `Dockerfile` and `docker-compose.yml` for containerized development and deployment.
*   **Rate Limiting:** Add middleware to limit requests per client.
*   **Configuration:** Load sensitive parts of DSN directly from env vars instead of constructing in code (minor improvement).