# API Documentation

This page documents the available API endpoints.

**Base URL:** `/v1` (All endpoints listed below are prefixed with `/v1`)

*(Note: This is a manually maintained list. Later I will implement Swagger/OpenAPI for auto-generated documentation).*

## Health Check

*   **Endpoint:** `GET /health`
*   **Description:** Checks the operational status of the API server.
*   **Success Response:**
    *   Code: `200 OK`
    *   Body: `OK`

## Items (`/items`)

See [[Guide: Adding a New Resource (CRUD)]] for how to implement Create/Update/Delete.

*   **Endpoint:** `GET /items`
    *   **Description:** Lists items with pagination, filtering, and sorting.
    *   **Query Parameters:**
        *   `page` (int, optional, default: 1): Page number to retrieve.
        *   `per_page` (int, optional, default: 15, max: 100): Number of items per page.
        *   `sort` (string, optional): Field and direction to sort by (e.g., `name_asc`, `created_at_desc`). Allowed fields: `name`, `slug`, `created_at`, `updated_at`. Default: `created_at_desc`.
        *   `name` (string, optional): Filter items by name (case-insensitive, partial match).
        *   `is_raw_material` (bool, optional): Filter by raw material status (`true` or `false`).
    *   **Success Response:**
        *   Code: `200 OK`
        *   Body: `PaginatedResponse` format.
            ```json
            {
              "total": 100,
              "per_page": 15,
              "current_page": 1,
              "last_page": 7,
              "from": 1,
              "to": 15,
              "data": [
                {
                  "id": 1,
                  "name": "Iron Ore",
                  "slug": "iron-ore",
                  "is_raw_material": true,
                  "description": null,
                  "image_url": null,
                  "created_at": "2023-10-27T10:00:00Z",
                  "updated_at": "2023-10-27T10:00:00Z"
                }
                // ... more items
              ]
            }
            ```

*   **Endpoint:** `GET /items/{itemID}`
    *   **Description:** Retrieves a single item by its numeric ID.
    *   **Path Parameters:**
        *   `itemID` (uint64): The unique identifier of the item.
    *   **Success Response:**
        *   Code: `200 OK`
        *   Body: `domain.Item` JSON object.
    *   **Error Responses:**
        *   `400 Bad Request`: If `itemID` is not a valid number.
        *   `404 Not Found`: If no item exists with the given `itemID`.

## Crafting Methods (`/crafting-methods`)

*(To be implemented)*

## Recipes (`/recipes`)

*(To be implemented)*

## Calculator (`/calculate`)

*(To be implemented)*