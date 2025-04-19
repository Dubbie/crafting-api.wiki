# Getting Started

This guide walks you through setting up the project environment and running the application locally.

## Prerequisites

*   **Go:** Version 1.18 or later installed. ([Download Go](https://golang.org/dl/))
*   **MySQL:** A running MySQL server instance.
*   **`migrate` CLI:** The `golang-migrate/migrate` command-line tool installed. ([Installation Guide](https://github.com/golang-migrate/migrate/tree/master/cmd/migrate))
*   **Git:** For cloning the repository.

## Setup Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/Dubbie/crafting-api.git
    cd crafting_api
    ```

2.  **Install Dependencies:**
    Download the Go modules defined in `go.mod`.
    ```bash
    go mod tidy
    ```

3.  **Configure Environment:**
    *   The application uses a `.env` file for configuration (database credentials, server port).
    *   Copy the example file:
        ```bash
        cp .env.example .env
        ```
    *   Edit the `.env` file with your specific settings:
        ```dotenv
        # .env
        SERVER_PORT=8080       # Port the API server will listen on
        DB_HOST=127.0.0.1      # Your MySQL host
        DB_PORT=3306           # Your MySQL port
        DB_USER=your_db_user   # Your MySQL username
        DB_PASSWORD=your_secret_password # Your MySQL password
        DB_NAME=crafting_db    # The name of the database to use
        ```
    *   **Important:** Add `.env` to your `.gitignore` file to prevent committing secrets!

4.  **Create Database:**
    Ensure the database specified in `DB_NAME` (e.g., `crafting_db`) exists on your MySQL server. You may need to create it manually using a MySQL client:
    ```sql
    CREATE DATABASE IF NOT EXISTS crafting_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    ```

5.  **Run Database Migrations:**
    *   Migrations define and update the database schema. They are located in the `migrations/` directory.
    *   Use the `migrate` CLI tool to apply them. You need to construct the database connection string (DSN) from your `.env` values.
    ```bash
    # Replace USER, PASS, HOST, PORT, DBNAME with your actual values from .env
    migrate -database 'mysql://USER:PASS@tcp(HOST:PORT)/DBNAME' -path migrations up

    # Example using typical local dev values:
    # migrate -database 'mysql://root:your_secret_password@tcp(127.0.0.1:3306)/crafting_db' -path migrations up
    ```
    *   If successful, this will create the necessary tables (`items`, `recipes`, etc.) in your database.

6.  **Run the Application:**
    *   Execute the main application file:
        ```bash
        go run ./cmd/server/main.go
        ```
    *   You should see output indicating the server is starting and listening on the configured port (e.g., `Server listening on port 8080`).

7.  **Verify:**
    Open your browser or use `curl` to check the health endpoint:
    ```bash
    curl http://localhost:8080/health
    ```
    You should receive an `OK` response with a `200` status code.

You now have the application running locally! You can proceed to interact with the API endpoints (see [[API Documentation]]).