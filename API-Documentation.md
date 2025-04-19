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

*   **Endpoint:** `POST /items`
    *   **Description:** Creates a new item.
    *   **Request Body:** `service.CreateItemRequest` JSON object.
        ```json
        {
          "name": "Copper Plate",
          "is_raw_material": false,
          "description": { "String": "A plate made of copper.", "Valid": true },
          "image_url": null
        }
        ```
    *   **Success Response:**
        *   Code: `201 Created`
        *   Body: The newly created `domain.Item` JSON object (including generated `id`, `slug`, `created_at`, `updated_at`).
    *   **Error Responses:**
        *   `400 Bad Request`: Invalid request body format or failed validation.
        *   `409 Conflict`: If an item with the same name or slug already exists.
        *   `500 Internal Server Error`: Other server-side errors.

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
*   **Endpoint:** `PUT /items/{itemID}`
    *   **Description:** Updates an existing item. Only fields provided in the request body are updated. `slug` is regenerated if `name` is changed.
    *   **Path Parameters:**
        *   `itemID` (uint64): The unique identifier of the item to update.
    *   **Request Body:** `service.UpdateItemRequest` JSON object. Fields are optional. `sql.NullString` should be used for `description` and `image_url` to allow setting them to `NULL`.
        ```json
        {
          "name": "Improved Copper Plate", // Optional: Update name (regenerates slug)
          "is_raw_material": null,        // Optional: Use pointer *bool if needed
          "description": { "String": "An improved plate.", "Valid": true } // Optional
        }
        ```
    *   **Success Response:**
        *   Code: `200 OK`
        *   Body: The updated `domain.Item` JSON object.
    *   **Error Responses:**
        *   `400 Bad Request`: Invalid request body format or `itemID`.
        *   `404 Not Found`: If no item exists with the given `itemID`.
        *   `409 Conflict`: If updating the name/slug conflicts with another existing item.
        *   `500 Internal Server Error`: Other server-side errors.

*   **Endpoint:** `DELETE /items/{itemID}`
    *   **Description:** Deletes an item.
    *   **Path Parameters:**
        *   `itemID` (uint64): The unique identifier of the item to delete.
    *   **Success Response:**
        *   Code: `204 No Content`
        *   Body: None.
    *   **Error Responses:**
        *   `400 Bad Request`: Invalid `itemID`.
        *   `404 Not Found`: If no item exists with the given `itemID`.
        *   `500 Internal Server Error`: Other server-side errors (e.g., database constraint issues if not handled).

## Crafting Methods (`/crafting-methods`)

*(To be implemented)*

## Recipes (`/recipes`)

*(To be implemented)*

## Calculator (`/calculate`)

*(To be implemented)*