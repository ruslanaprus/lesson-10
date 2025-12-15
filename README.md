# Java Spring application with SQLite

## Getting Started

If you are configuring Hibernate to use SQLite in your `application.properties` file for a Spring Boot project, you should specify the correct Hibernate dialect. For SQLite, you can use `org.hibernate.community.dialect.SQLiteDialect` (Hibernate 6 or later).
```properties
# SQLite database configuration
spring.datasource.url=${DB_URL}   # Example: jdbc:sqlite:database.db
spring.datasource.driver-class-name=org.sqlite.JDBC

# Hibernate dialect for SQLite
spring.jpa.properties.hibernate.dialect=org.hibernate.community.dialect.SQLiteDialect
```
**Note**: Hibernate expects `BIGINT` for the `id` field in `Note` entity, which corresponds to Java's `Long`. SQLite does not have a native `BIGINT`, but in SQLite the `INTEGER` type can store up to 8-byte signed integers, which is sufficient for Java's `Long`. However, Hibernate is expecting a column type explicitly mapped to `BIGINT`, and SQLite's `INTEGER` is not recognized as such during schema validation. To solve this we can explicitly specify the SQL column type in the `@Column` annotation:
```Java
@Column(name = "id", columnDefinition = "INTEGER")
private Long id;
```

### Prerequisites

- **Java 21**: Ensure Java 21 is installed on your system.
- **Gradle**: This project uses Gradle for dependency management and build tasks.

### Installation

1. Clone the repository:
```shell
git clone git@github.com:ruslanaprus/spring-app-sqlite.git
cd spring-app-sqlite
```
2. Database Configuration: Copy the `.env.example` file into `.env`, and populate it with your DB details (key: [DB_URL]). This file will be used to set DB properties for your application.

3. Build the project:
```shell
./gradlew clean build
```
4. Run the application:
```shell
./gradlew bootRun
```

### Application Endpoints
This application exposes several HTTP endpoints grouped by authentication and note management functionality. Access to most endpoints is secured using Spring Security and requires authentication, except for login and signup pages.

**Public Endpoints** (No Authentication Required): These endpoints are accessible without logging in

| Method | Path         | Description |
|--------|--------------|-------------|
| GET    | /login       | Displays the login page |
| POST   | /login       | Authenticates a user using email and password |
| GET    | /signup      | Displays the signup (registration) page |
| POST   | /signup      | Creates a new user account |
| GET    | /login.html  | Login page (alternative path) |

**Authentication and Session Management**

| Method | Path      | Description                                                                   |
|--------|-----------|-------------------------------------------------------------------------------|
| POST   | /logout   | Logs out the current user, invalidates the session, and clears authentication |

Only one active session per user is allowed.

If a session expires, the user is redirected to:
`/login?error=SessionExpired`

If an invalid session is detected, the user is redirected to:
`/login?error=InvalidSession`

**Secured Endpoints** (Authentication Required): all endpoints below require the user to be logged in

| Method | Path | Description |
|--------|------|-------------|
| GET    | /note/list | Displays a paginated list of all notes |
| GET    | /note/create | Displays the form to create a new note |
| POST   | /note/create | Creates a new note |
| GET    | /note/edit?id={id} | Displays the edit form for a specific note |
| POST   | /note/edit | Updates an existing note |
| POST   | /note/delete | Deletes a note by ID |
| GET    | /note/search | Searches notes by keyword with pagination |



