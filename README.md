# Java 21 Spring Boot Template

A comprehensive Spring Boot template project using Java 21 with modern development practices and essential dependencies pre-configured.

## Features

- **Java 21** - Latest LTS version with modern language features
- **Spring Boot 3.2.0** - Latest Spring Boot with native compilation support
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database integration with Hibernate
- **H2 Database** - In-memory database for development
- **Flyway** - Database migration management
- **Lombok** - Boilerplate code reduction
- **Spring Boot Actuator** - Production-ready monitoring and metrics
- **Bean Validation** - Request/response validation
- **Maven Wrapper** - Consistent Maven version across environments

## Quick Start

### Prerequisites

- Java 21 or later
- Maven 3.6+ (or use included Maven wrapper)

### Clone and Setup

1. Clone this repository:
```bash
git clone <your-repo-url>
cd java-21-template
```

2. Update project details:
   - Change `groupId` and `artifactId` in `pom.xml`
   - Update package names from `com.example.template` to your desired package
   - Modify `spring.application.name` in `application.yml`

3. Run the application:
```bash
./mvnw spring-boot:run
```

## Endpoints

### Public Endpoints
- `GET /hello` - Simple greeting endpoint
- `GET /h2-console` - H2 database console (dev only)

### API Endpoints (requires authentication)
- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `GET /api/users/username/{username}` - Get user by username
- `POST /api/users` - Create new user
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user

### Monitoring Endpoints
- `GET /actuator/health` - Application health check
- `GET /actuator/info` - Application information
- `GET /actuator/metrics` - Application metrics

## Configuration

### Environment Variables
- `PROJECT_NAME` - Application name (default: java-21-template)
- `SPRING_PROFILES_ACTIVE` - Active Spring profile (default: dev)
- `SERVER_PORT` - Server port (default: 8080)
- `LOG_LEVEL` - Logging level (default: INFO)

### Database Configuration
The template uses H2 in-memory database by default. To use a different database:

1. Add the appropriate driver dependency to `pom.xml`
2. Update `application.yml` datasource configuration
3. Update Flyway migration scripts for your database dialect

## Development

### Running Tests
```bash
./mvnw test
```

### Building
```bash
./mvnw clean package
```

### Database Migrations
Database migrations are handled by Flyway and located in `src/main/resources/db/migration/`.

To create a new migration:
1. Create a new file following the naming pattern: `V{version}__{description}.sql`
2. Write your SQL migration script
3. Restart the application to apply migrations

### Adding New Features

1. **Entities**: Add to `com.example.template.entity` package
2. **Repositories**: Add to `com.example.template.repository` package
3. **Controllers**: Add to `com.example.template.controller` package
4. **Configuration**: Add to `com.example.template.config` package

## Security

The template includes Spring Security with:
- `/hello` endpoint publicly accessible
- All other endpoints require authentication
- HTTP Basic authentication enabled
- Default security headers applied

To customize security configuration, modify `SecurityConfig.java`.

## Technology Stack

- **Java 21** - Programming language
- **Spring Boot 3.2.0** - Framework
- **Spring Security** - Security
- **Spring Data JPA** - Data access
- **Hibernate** - ORM
- **H2** - Database
- **Flyway** - Database migrations
- **Lombok** - Code generation
- **Maven** - Build tool
- **JUnit 5** - Testing framework

## License

This template is provided as-is for educational and development purposes.

## Contributing

This is a template repository. Customize it for your specific needs and contribute back improvements if desired.