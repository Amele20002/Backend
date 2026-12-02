# Addis Eats API — Endpoint Design

**Project:** Addis Eats  
**API Version:** v1  
**Base Path:** `/api/v1`

## 1. Introduction

The Addis Eats API allows customers and restaurant staff to access restaurant information, view menus, place food orders, make payments, and manage authentication.

All API endpoints use the `/api/v1` version prefix.

## 2. Endpoint Table

| No. | Method | Path | Purpose | Success Status | Failure Status |
|---:|---|---|---|---:|---:|
| 1 | GET | `/api/v1/restaurants` | Retrieve all restaurants | 200 OK | 500 Internal Server Error |
| 2 | POST | `/api/v1/restaurants` | Create a new restaurant | 201 Created | 400 Bad Request |
| 3 | GET | `/api/v1/restaurants/{restaurantId}` | Retrieve a restaurant by its ID | 200 OK | 404 Not Found |
| 4 | GET | `/api/v1/restaurants/{restaurantId}/menus` | Retrieve the menu items of a restaurant | 200 OK | 404 Not Found |
| 5 | POST | `/api/v1/restaurants/{restaurantId}/menus` | Add a new menu item to a restaurant | 201 Created | 400 Bad Request |
| 6 | GET | `/api/v1/menus/{menuItemId}` | Retrieve a menu item by its ID | 200 OK | 404 Not Found |
| 7 | POST | `/api/v1/orders` | Create a new customer order | 201 Created | 422 Unprocessable Content |
| 8 | GET | `/api/v1/orders` | Retrieve the customer's orders | 200 OK | 401 Unauthorized |
| 9 | GET | `/api/v1/orders/{orderId}` | Retrieve a specific order | 200 OK | 404 Not Found |
| 10 | PATCH | `/api/v1/orders/{orderId}` | Update part of an order, such as its status | 200 OK | 409 Conflict |
| 11 | POST | `/api/v1/orders/{orderId}/payments` | Create a payment for an order | 201 Created | 409 Conflict |
| 12 | GET | `/api/v1/payments/{paymentId}` | Retrieve payment information | 200 OK | 404 Not Found |
| 13 | POST | `/api/v1/users` | Register a new customer account | 201 Created | 409 Conflict |
| 14 | POST | `/api/v1/sessions` | Authenticate a user and create a login session | 201 Created | 401 Unauthorized |
| 15 | GET | `/api/v1/sessions/current` | Retrieve the current user's session information | 200 OK | 401 Unauthorized |
| 16 | DELETE | `/api/v1/sessions/current` | End the current user's session (logout) | 204 No Content | 401 Unauthorized |

## 3. Query Parameters

Query parameters are used to filter, sort, or limit results without changing the resource path.

Examples:

- `/api/v1/restaurants?area=Bole` — retrieve restaurants in Bole.
- `/api/v1/restaurants?sort=name` — sort restaurants by name.
- `/api/v1/orders?page=1&limit=10` — retrieve the first page of orders.

## 4. API Design Rules

The following rules are followed throughout this design:

1. All endpoints use the `/api/v1` version prefix.
2. Resource names are nouns rather than action words.
3. Collection names use plural nouns, such as `restaurants`, `orders`, and `payments`.
4. Resource identifiers are placed in the URL path.
5. Query parameters are used for filtering, sorting, and pagination.
6. HTTP methods describe the action being performed.
7. Each endpoint has a success status code and a likely failure status code.
8. The `201 Created` status is used when a new resource is created.
9. The `204 No Content` status is used when logout succeeds without returning a response body.
10. Client input errors are not reported as server errors (`500`).

## 5. Conclusion

This endpoint design provides the API structure for the Addis Eats application. It defines how clients communicate with the backend and how the backend responds to requests. The design will serve as a guide when implementing the API in the following backend development lessons.