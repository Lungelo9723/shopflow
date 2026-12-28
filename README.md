# ShopFlow

A REST API for an online store, built with Spring Boot. Customers browse products,
fill a cart and place orders; admins manage stock and orders.

> **Status:** in development. Phase 0 (project setup).

## Features (planned)

- Product catalogue with search, filters and pagination
- JWT login with customer and admin roles
- Shopping cart and checkout with simulated payment
- Stock protection against overselling (optimistic locking)

## Tech stack

Java 21 · Spring Boot 4 · Maven · MySQL 8.4 · Flyway · Spring Security (JWT)
· JUnit 5 · Testcontainers · Docker · GitHub Actions · AWS

## Running locally

**Prerequisites:** Java 21 or newer (a JDK) and MySQL 8.4, with a `shopflow_db` database and a user
that has rights on it.

Set the database connection as environment variables (PowerShell):

    $env:DB_URL = "jdbc:mysql://localhost:3306/shopflow_db"
    $env:DB_USERNAME = "shopflow"
    $env:DB_PASSWORD = Read-Host "DB password"

Then, from the project folder, start the app:

    .\mvnw.cmd spring-boot:run

## Design decisions

Why things are built the way they are: [docs/decisions.md](docs/decisions.md).
