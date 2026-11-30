# Last Mile Delivery Optimization System

Spring Boot service for last-mile delivery operations, providing foundational order management APIs and workflow building blocks.

## Tech Stack
- Java 17
- Spring Boot 3 (Web, Data JPA, Validation)
- H2 in-memory database
- Lombok
- Gradle

## Getting Started

### Prerequisites
- Java 17+
- Gradle wrapper included (`./gradlew`)

### Run
```bash
./gradlew bootRun
```

The app starts on `http://localhost:8080`.

## Project Structure
- `src/main/java/com/delivery/lastmile/order/` - order domain, controller, service, repository, and DTOs
- `src/main/resources/application.properties` - application configuration
- `src/test/` - application tests

## Build & Test
```bash
./gradlew build
./gradlew test
```
