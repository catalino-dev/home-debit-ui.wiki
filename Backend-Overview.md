# Backend: Overview

> The `home-debit` backend is a local project without a published GitHub
> repository yet, so source references on this page are plain paths, not
> clickable links.

## What it does

The `home-debit` Spring Boot application serves customer registration and
profile lookup endpoints. It validates registration payloads, checks email
uniqueness, persists customer records through Spring Data JPA, and maps the
entity to a response record.

The REST controller is rooted at `/api/customers`. PostgreSQL is the
persistence store; Flyway manages the schema and Hibernate validates the
mapped schema at startup. There is no configured external service or
messaging integration in the current backend source.

The Flutter frontend ([home-debit-ui](https://github.com/catalino-dev/home-debit-ui))
is a separate sibling project. Its registration service calls
`POST /api/customers` and passes the persisted API response to the profile
screen.

## Key responsibilities

* Validate and register a customer.
* Reject duplicate email addresses with HTTP `409 Conflict`.
* Retrieve a customer by numeric ID.
* Persist customer data in PostgreSQL.
* Apply schema migrations using Flyway.

## Technology stack

| Layer | Technology |
|---|---|
| Language/runtime | Java 25 |
| Framework | Spring Boot 4.0.0 |
| Web | Spring MVC |
| Persistence | Spring Data JPA / Hibernate |
| Database | PostgreSQL 17 in local Compose and integration tests |
| Schema migrations | Flyway |
| Build | Gradle wrapper |
| Tests | JUnit, Spring MockMvc, Testcontainers |

## Entry points

* [Backend: Customer API](Backend-Customer-API) — `POST /api/customers`,
  `GET /api/customers/{id}`
* [Backend: Data and Persistence](Backend-Data-and-Persistence) — API
  records and database mapping
* [Backend: Configuration](Backend-Configuration) — local datasource and
  runtime settings

## Local run

See [Local Development](Local-Development). The app listens on port `8080`
and expects PostgreSQL at `localhost:5432` by default.

## Source paths

* `home-debit/build.gradle`
* `home-debit/src/main/java/ph/hcph/homedebit/customer/CustomerController.java`
* `home-debit/src/main/resources/application.yml`
