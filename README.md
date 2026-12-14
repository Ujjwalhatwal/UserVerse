# UserVerse

UserVerse is a REST API for user account management, built with Spring Boot. It supports account registration, login and logout, profile management, password changes, and role-based access for administrators.

## Features

- Register and authenticate users
- Issue JWTs in an HTTP-only `JWT` cookie
- View and update user profiles and change passwords
- Restrict administrator account creation to users with the `ADMIN` role
- Explore the API with the generated OpenAPI/Swagger UI

## Technology

- Java 17
- Spring Boot 4
- Spring Security and JWT
- Spring Data JPA and MySQL
- Maven

## Prerequisites

- JDK 17 or newer
- MySQL

## Configuration

The application runs with the `prod` Spring profile by default. Configure these environment variables before starting it:

| Variable | Description |
| --- | --- |
| `DB_URL` | JDBC URL for the MySQL database, for example `jdbc:mysql://localhost:3306/user_management_db` |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET_KEY` | Secret used to sign JWTs; set a strong, private value |

The application listens on port `8085`. JPA schema updates are enabled by the current configuration.

## Run locally

Set the environment variables for your shell, then start the application from the project root:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/user_management_db"
$env:DB_USERNAME = "your-mysql-username"
$env:DB_PASSWORD = "your-mysql-password"
$env:JWT_SECRET_KEY = "replace-with-a-long-random-secret"
.\mvnw.cmd spring-boot:run
```

On macOS or Linux, use the Maven wrapper script:

```bash
export DB_URL="jdbc:mysql://localhost:3306/user_management_db"
export DB_USERNAME="your-mysql-username"
export DB_PASSWORD="your-mysql-password"
export JWT_SECRET_KEY="replace-with-a-long-random-secret"
./mvnw spring-boot:run
```

Create the database before startup, or include `createDatabaseIfNotExist=true` in `DB_URL` and use a MySQL account with permission to create it.

## API

All endpoints are relative to `http://localhost:8085`.

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a regular user |
| `POST` | `/api/auth/login` | Public | Log in with a username and password; sets the JWT cookie |
| `POST` | `/api/auth/logout` | Public | Expire the JWT cookie |
| `GET` | `/api/auth/currentUser` | Authenticated | Get the current user's profile |
| `GET` | `/api/user/getUserById/{userId}` | Authenticated | Get a user by ID |
| `GET` | `/api/user/getUserByUsername/{username}` | Authenticated | Get a user by username |
| `GET` | `/api/user/getAllUsers` | Authenticated | List users |
| `PUT` | `/api/user/changePassword/{userId}` | Authenticated | Change a user's password |
| `PUT` | `/api/user/updateUser/{userId}` | Authenticated | Update a user's profile |
| `DELETE` | `/api/user/deleteUser/{userId}` | Authenticated | Delete a user |
| `POST` | `/api/admin/register` | `ADMIN` role | Register an administrator |

Registration accepts a JSON body with `username`, `email`, and `password`. Login accepts `username` and `password`. Authenticated requests should include the `JWT` cookie returned by login.

Swagger UI is available at [http://localhost:8085/swagger-ui/index.html](http://localhost:8085/swagger-ui/index.html).

## Build and test

```powershell
.\mvnw.cmd test
```

```bash
./mvnw test
```
