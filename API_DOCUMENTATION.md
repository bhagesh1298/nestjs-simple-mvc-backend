# Simple MVC Backend API Documentation

## Base URL
```
http://localhost:3000
```

## Interactive API Documentation (Swagger)
```
http://localhost:3000/api
```

> **Note**: The Swagger UI provides an interactive interface where you can test all API endpoints directly from your browser.

## Endpoints

### Users

#### 1. Create User
- **POST** `/users`
- **Body:**
  ```json
  {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "age": 30
  }
  ```
- **Response:** `201 Created`
  ```json
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "age": 30,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
  ```

#### 2. Get All Users
- **GET** `/users`
- **Response:** `200 OK`
  ```json
  [
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "age": 30,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ]
  ```

#### 3. Get User by ID
- **GET** `/users/:id`
- **Response:** `200 OK`
  ```json
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "age": 30,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
  ```

#### 4. Update User
- **PATCH** `/users/:id`
- **Body:**
  ```json
  {
    "firstName": "Jane",
    "age": 31
  }
  ```
- **Response:** `200 OK`
  ```json
  {
    "id": 1,
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "age": 31,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
  ```

#### 5. Delete User
- **DELETE** `/users/:id`
- **Response:** `204 No Content`

#### 6. Find User by Email
- **GET** `/users/email/:email`
- **Response:** `200 OK`
  ```json
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "age": 30,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
  ```

## Error Responses

### 400 Bad Request
```json
{
  "statusCode": 400,
  "message": [
    "firstName should not be empty",
    "email must be an email"
  ],
  "error": "Bad Request"
}
```

### 404 Not Found
```json
{
  "statusCode": 404,
  "message": "User with ID 999 not found",
  "error": "Not Found"
}
```

## Data Validation Rules

- `firstName`: Required, string
- `lastName`: Required, string  
- `email`: Required, valid email format, unique
- `age`: Optional, integer between 1 and 120
