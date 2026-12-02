# FoodieBuddy — Backend Server

Java and Spring Boot backend for FoodieBuddy, a multimodal AI-powered Korean food discovery application designed for international users with dietary restrictions.

Developed as part of a three-member undergraduate capstone project at Ewha Womans University (2024).

[Project Overview](https://github.com/Powerful-Unicorn) | [Chat Server](https://github.com/Powerful-Unicorn/FoodieBuddy_Server_Chat) | [Frontend](https://github.com/Powerful-Unicorn/FoodieBuddy_Client)

## Key Backend Features

- Account registration and login, including duplicate-email detection.
- Two-step dietary preference onboarding: initialize ingredient restrictions based on selected religious and vegetarian dietary categories, then allow users to customize individual ingredients.
- Dietary profile retrieval and updates across nine ingredient categories, including meat, eggs, dairy, seafood, nuts, gluten, fruit, vegetables, and other ingredients.
- Menu bookmark toggling, rating updates, and retrieval of bookmarked menus for a user.
- OpenAPI documentation and centralized handling of custom exceptions and binding errors.

## Architecture

```mermaid
flowchart TD
    C[Client] --> A[REST Controllers]
    A --> S[Service Layer]
    S --> R[Spring Data JPA Repositories]
    R --> D[(MySQL)]
```

The application separates HTTP request handling, business logic, and data persistence into controller, service, and repository layers. Request and response DTOs define API payloads separately from JPA entities. Transactional service methods manage updates to persistent entities.

The broader FoodieBuddy project includes a separate Python chat server and AI module; this repository focuses on user profiles and menu-related application data.

### Core Data Model

```mermaid
erDiagram
    USER ||--o{ MENU : has
    USER {
        Long userId PK
        String email
        String username
        String religion
        String vegetarian
    }
    MENU {
        Long menuId PK
        Long userId FK
        String name
        String pronunciation
        int star
        Boolean isBookmarked
    }
```

The diagram highlights selected fields in the two entities used by the implemented user and menu APIs. Additional dietary restriction fields are stored on the user entity.

## REST API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/user/signup` | Register an account |
| POST | `/user/login` | Check account credentials and return user information |
| POST | `/user/dr1` | Initialize dietary restrictions |
| PUT | `/user/dr2` | Customize ingredient restrictions |
| PUT | `/user/dr` | Update dietary profile |
| GET | `/user/dr/{userId}` | Retrieve dietary profile |
| PATCH | `/menu/bookmark/{userId}` | Toggle a menu bookmark |
| PATCH | `/menu/star/{userId}` | Update a menu rating |
| GET | `/menu/{userId}` | Retrieve bookmarked menus |

Interactive API documentation is configured through Springdoc OpenAPI (Swagger UI).

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.2.6, Spring Web |
| Persistence | Spring Data JPA, MySQL |
| API Documentation | Springdoc OpenAPI 2.0.2 |
| Build | Gradle |
| Deployment | Docker, Docker Hub, Amazon EC2, Amazon RDS (documented project stack) |
| Automation | GitHub Actions |
| Development | IntelliJ IDEA, Git, GitHub |

## Deployment Workflow

The GitHub Actions workflow is configured to trigger on pushes to the `deploy` branch.

```mermaid
flowchart LR
    A[Push to deploy branch] --> B[GitHub Actions]
    B --> C[Gradle build]
    C --> D[Docker ARM64 image]
    D --> E[Docker Hub]
    E --> F[EC2 deployment via SSH]
```

The workflow generates application configuration from GitHub Actions secrets, builds the application, publishes an ARM64 Docker image, and updates the container on the remote server via SSH. The current workflow skips tests during the build.

## Getting Started

### Prerequisites

- JDK 17
- MySQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Powerful-Unicorn/FoodieBuddy_Server.git
cd FoodieBuddy_Server
```

### 2. Configure MySQL

Create `src/main/resources/application.yml` and configure a local database:

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/foodiebuddy?createDatabaseIfNotExist=true&characterEncoding=UTF-8&characterSetResults=UTF-8
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: update
    generate-ddl: true
    show-sql: true
    open-in-view: false
```

Set the `DB_USERNAME` and `DB_PASSWORD` environment variables before running the application. Do not commit actual credentials. The repository ignores `application.yml`.

### 3. Run the application

```bash
chmod +x gradlew
./gradlew bootRun
```

With default Spring Boot settings, the server runs on `http://localhost:8080`, and Swagger UI is available at `http://localhost:8080/swagger-ui/index.html`.

## Project Status

This repository is an academic prototype, not a production-ready service. Authentication, access control, credential handling, input validation, and automated testing require further hardening before public deployment. Dietary information should not be treated as a guarantee of food safety.

## Developer

[Minseo Son](https://github.com/minseoooooo) — Team Leader & Backend Developer

## Related Repositories

- [FoodieBuddy Project Overview](https://github.com/Powerful-Unicorn)
- [FoodieBuddy Server Chat](https://github.com/Powerful-Unicorn/FoodieBuddy_Server_Chat)
- [FoodieBuddy AI](https://github.com/Powerful-Unicorn/FoodieBuddy_AI)
- [FoodieBuddy Client](https://github.com/Powerful-Unicorn/FoodieBuddy_Client)
