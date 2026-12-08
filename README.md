# Spring RBAC with JWT

An authentication and authorization service I built to understand role and permission based access in Spring Security properly.

## What's inside

- Sign in with an access token and a refresh token (JWT)
- Users, roles, permissions, and permission groups, all stored in the database
- Seeders that create default roles, permissions and an admin user at startup
- Custom entry point for clean 401 responses

## Stack

Java, Spring Boot, Spring Security, JWT, Spring Data JPA.

## Run it

```bash
./mvnw spring-boot:run
```
