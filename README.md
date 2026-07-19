# AI Learning Studio

AI Learning Studio is a planned production-grade, cloud-native learning platform built with Java, Spring Boot, Spring Cloud, Gradle, and microservices. This repository is currently in **Phase 1: Project Bootstrap** and intentionally contains only the project foundation.

> Phase 1 does not include business logic, REST APIs, controllers, entities, database configuration, authentication, or service-specific implementations.

## Technology Stack

- Java 17
- Gradle multi-module build
- Spring Boot dependency alignment
- Spring Cloud dependency alignment
- JUnit 5 for test execution
- Docker, Kubernetes, and GitHub Actions directories reserved for future infrastructure work

## Project Structure

```text
ai-learning-studio/
├── common-library/
├── config-server/
├── service-registry/
├── api-gateway/
├── auth-service/
├── user-service/
├── course-service/
├── document-service/
├── llm-service/
├── chat-service/
├── quiz-service/
├── notification-service/
├── analytics-service/
├── docker/
├── k8s/
├── docs/
│   └── adr/
├── .github/
│   └── workflows/
├── build.gradle
├── settings.gradle
└── gradlew
```

## Modules

| Module | Phase 1 Purpose |
| --- | --- |
| `common-library` | Shared library module scaffold only. |
| `config-server` | Configuration service scaffold only. |
| `service-registry` | Service discovery scaffold only. |
| `api-gateway` | Gateway scaffold only. |
| `auth-service` | Authentication service scaffold only. |
| `user-service` | User service scaffold only. |
| `course-service` | Course service scaffold only. |
| `document-service` | Document service scaffold only. |
| `llm-service` | LLM integration service scaffold only. |
| `chat-service` | Chat service scaffold only. |
| `quiz-service` | Quiz service scaffold only. |
| `notification-service` | Notification service scaffold only. |
| `analytics-service` | Analytics service scaffold only. |

Each module has the standard Gradle source layout:

```text
src/main/java
src/main/resources
src/test/java
src/test/resources
```

## Development Workflow

1. Work from feature branches only. For Phase 1, use `feature/bootstrap`.
2. Do not commit directly to `main` or `develop`.
3. Keep bootstrap changes limited to build configuration, documentation, and empty project structure.
4. Run the full build before committing:

   ```bash
   ./gradlew clean build
   ```

5. Use Conventional Commits, for example:

   ```text
   chore(project): initialize bootstrap project structure
   ```

## Build

Use the Gradle Wrapper:

```bash
./gradlew clean build
```

The root Gradle build configures Java 17 source and target compatibility for all modules and shares dependency alignment across subprojects.

## Architecture Status

This repository currently defines the intended module boundaries only. Future phases can add service-specific Spring Boot applications, APIs, persistence, authentication, messaging, observability, and deployment manifests in controlled increments.
