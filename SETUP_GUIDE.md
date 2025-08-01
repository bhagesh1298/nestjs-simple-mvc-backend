# Setup Guide for NestJS MVC Backend with PostgreSQL

## Prerequisites

1. **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
2. **PostgreSQL** (v12 or higher) - [Download](https://www.postgresql.org/download/)

## PostgreSQL Setup

### Option 1: Local PostgreSQL Installation

1. **Install PostgreSQL** on your system
2. **Create a database:**
   ```sql
   CREATE DATABASE nestjs_mvc_db;
   ```
3. **Create a user (optional):**
   ```sql
   CREATE USER your_username WITH ENCRYPTED PASSWORD 'your_password';
   GRANT ALL PRIVILEGES ON DATABASE nestjs_mvc_db TO your_username;
   ```

### Option 2: Using Docker

```bash
# Run PostgreSQL in Docker
docker run --name postgres-db -e POSTGRES_PASSWORD=password -e POSTGRES_DB=nestjs_mvc_db -p 5432:5432 -d postgres:13
```

## Environment Configuration

1. **Update .env file** with your database credentials:
   ```env
   DB_HOST=localhost
   DB_PORT=5432
   DB_USERNAME=postgres
   DB_PASSWORD=password
   DB_NAME=nestjs_mvc_db
   PORT=3000
   ```

## Running the Application

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the application:**
   ```bash
   # Development mode
   npm run start:dev
   
   # Production mode
   npm run start:prod
   ```

3. **The API will be available at:**
   ```
   http://localhost:3000
   ```

## Testing the API

### Using curl:

```bash
# Create a user
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe", 
    "email": "john.doe@example.com",
    "age": 30
  }'

# Get all users
curl http://localhost:3000/users

# Get user by ID
curl http://localhost:3000/users/1

# Update user
curl -X PATCH http://localhost:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"age": 31}'

# Delete user
curl -X DELETE http://localhost:3000/users/1
```

### Using Postman or Insomnia:
Import the provided API collection or manually test the endpoints using the API documentation.

## Project Structure

```
src/
├── users/
│   ├── dto/
│   │   ├── create-user.dto.ts
│   │   └── update-user.dto.ts
│   ├── entities/
│   │   └── user.entity.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   └── users.module.ts
├── app.controller.ts
├── app.service.ts
├── app.module.ts
└── main.ts
```

## Key Features Implemented

- ✅ **MVC Architecture** (Model-View-Controller)
- ✅ **TypeScript** with strong typing
- ✅ **PostgreSQL** database integration
- ✅ **TypeORM** for database operations
- ✅ **Full CRUD Operations** (Create, Read, Update, Delete)
- ✅ **Data Validation** using class-validator
- ✅ **Error Handling** with proper HTTP status codes
- ✅ **Environment Configuration**
- ✅ **CORS** enabled for cross-origin requests

## Troubleshooting

### Common Issues:

1. **Database Connection Error:**
   - Verify PostgreSQL is running
   - Check database credentials in .env file
   - Ensure database exists

2. **Port Already in Use:**
   - Change PORT in .env file
   - Kill process using the port: `netstat -ano | findstr :3000`

3. **Module Not Found Errors:**
   - Run `npm install` to install dependencies
   - Clear node_modules and reinstall if needed
