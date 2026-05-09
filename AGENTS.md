# AGENTS.md

## Build Commands
- `./mvnw spring-boot:run` - Run application
- `./mvnw clean package` - Build JAR
- `./mvnw test` - Run tests (requires PostgreSQL)

## Prerequisites
- PostgreSQL running at `localhost:5432`
- Database `boober` must exist
- Credentials: `postgres` / `hesoyam`
- Java 17

## Architecture
- Spring Boot 3.3.0, Java 17, Maven
- Package: `com.example.demo`
- Entry: `DemoApplication.java`
- Auth: JWT via `JwtService.java`, `SecurityConfiguration.java`
- Entities: `User.java` (Lombok-generated getters/setters)

## Testing
- Uses `@SpringBootTest` - requires PostgreSQL connection
- No H2 - integration tests hit real DB
- Schema auto-created via `ddl-auto=update`