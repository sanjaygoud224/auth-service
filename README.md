# Auth Service (Spring Boot + MySQL)

Signup + Signin REST API. Layers: controller -> service -> repository -> MySQL.

## Setup
1. Install and start MySQL (port 3306).
2. Edit `src/main/resources/application.properties` -> set your MySQL username / password.
3. Run (Java 17+):  `mvn spring-boot:run`  (or run `AuthServiceApplication` from your IDE)

The database `auth_db` and the table `users` are created automatically on startup.

## Table: users
| column     | type         | notes              |
|------------|--------------|--------------------|
| id         | BIGINT       | PK, auto increment |
| username   | VARCHAR(50)  | unique, not null   |
| password   | VARCHAR(255) | BCrypt hash        |
| created_at | DATETIME(6)  | set on insert      |

## Endpoints (Postman)
POST http://localhost:8080/api/auth/signup  -> 201
POST http://localhost:8080/api/auth/signin  -> 200

Body: { "username": "john", "password": "secret123" }

Errors: 400 validation, 409 username taken, 401 bad credentials.
