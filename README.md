# IT Support Ticket System API

A Spring Boot REST API for employee IT requests. It includes JWT authentication, employee and IT-support roles, ticket updates, comments and audit logs.

> **Attribution:** This repository is a fork of [alfahami/it-support-ticket-system](https://github.com/alfahami/it-support-ticket-system). Refer to the upstream repository and its MIT licence for the original project.

## What the API covers

- User registration and JWT authentication
- Employee and IT-support role checks
- Ticket creation, retrieval, updates and deletion
- Separate ticket information and status update endpoints
- Ticket comments and audit history
- Swagger / OpenAPI documentation

## Tech stack

- Java 17
- Spring Boot 3.4
- Spring Security
- Spring Data JPA
- H2 in-memory database
- Auth0 Java JWT
- Maven

Oracle SQL and Java Swing are not part of the current implementation.

## Run locally

Requirements: JDK 17 and Maven.

```bash
git clone https://github.com/kadaridhaman22/IT-Support-Ticket-System-.git
cd IT-Support-Ticket-System-
mvn clean test
mvn spring-boot:run
```

The API runs on `http://localhost:8080`.

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- H2 console: `http://localhost:8080/h2-console`

The local H2 connection is configured in `src/main/resources/application.properties`.

## Main endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/users` | Register a user |
| POST | `/user/authenticate` | Get a JWT |
| POST | `/users/{id}/tickets` | Create a ticket |
| GET | `/users/{id}/tickets/{ticketId}` | Retrieve a ticket |
| PATCH | `/users/{id}/tickets/{ticketId}/info` | Update ticket details |
| PATCH | `/users/{id}/tickets/{ticketId}/status` | Update ticket status |
| GET | `/users/{id}/tickets/{ticketId}/audit-logs` | Read ticket audit history |

A Postman collection is included in the repository.
