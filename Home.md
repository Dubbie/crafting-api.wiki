      
# Welcome to the Go Crafting API & Calculator Wiki!

This Wiki serves as the central documentation hub for the Go Crafting API project. Its goal is to explain the project's design, architecture, underlying concepts, and provide practical guides for development and extension.

## Project Goal

To create a robust and maintainable RESTful API backend using Go for managing game crafting data (items, recipes, methods) and potentially calculating crafting requirements.

## Key Technologies

*   **Language:** Go (1.18+)
*   **Web Framework/Router:** Chi (v5)
*   **Database:** MySQL
*   **Database Interaction:** `database/sql`, `go-sql-driver/mysql`, `sqlx`
*   **Query Building:** Squirrel
*   **Migrations:** `golang-migrate/migrate`
*   **Configuration:** Viper (`.env`)
*   **Request Parsing:** `gorilla/schema`

## Quick Links

*   [[Getting Started]] - How to set up and run the project locally.
*   [[Architecture & Concepts]] - Understand the design principles and patterns used.
*   [[Project Directory Structure]] - Learn where different parts of the code live.
*   [[Guide: Adding a New Resource (CRUD)]] - Step-by-step instructions for adding new models and endpoints.
*   [[API Documentation]] - Details about the available API endpoints.
*   [[Roadmap]] - Planned features and future work.

## Philosophy

This project aims to follow Go best practices, emphasizing:

*   **Clarity & Readability:** Code should be easy to understand.
*   **Testability:** Design choices (interfaces, DI) facilitate unit and integration testing.
*   **Maintainability:** A clear structure makes the project easier to evolve.
*   **Explicitness:** Dependencies and configurations are handled explicitly, avoiding hidden "magic".

    