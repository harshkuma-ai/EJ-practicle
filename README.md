# Student Management API

A RESTful backend service built with Spring Boot for managing students and their enrolled courses. It provides CRUD operations, name/email search queries, pagination and sorting, Jakarta Bean Validation with centralized error handling, MySQL persistence via Spring Data JPA, and HTTP Basic authentication.

## Key Features

- **Student & Course Management**: Full CRUD endpoints for students along with course creation and listing.
- **One-to-Many Mapping**: Models a `Student` to `Course` relationship using `@OneToMany` and `@ManyToOne`, handling JSON serialization cleanly with `@JsonManagedReference` and `@JsonBackReference`.
- **Search, Pagination & Sorting**: Derived JPA repository queries (`findByName`, `findByNameContaining`, `findByEmail`) plus `Pageable` and `Sort` support.
- **Request Validation & Error Handling**: Validates student payloads (`name`, `email`) with `@Valid` and returns structured `400 Bad Request` field error maps via `@RestControllerAdvice`.
- **Security**: Secures all endpoints with Spring Security HTTP Basic authentication while keeping `GET /hello` publicly accessible.
- **Environment-Based Config**: Loads database and API credentials from a git-ignored `.env` file.
- **Integration Tests**: Includes MockMvc tests covering public access, authentication enforcement, and validation responses.

## Tech Stack

- **Language**: Java 21
- **Framework**: Spring Boot 4.2.0 (Spring MVC, Spring Data JPA, Spring Security, Spring Validation)
- **Database**: MySQL (`mysql-connector-j`)
- **Testing**: JUnit 5, Spring Boot Test, MockMvc
- **Build Tool**: Maven Wrapper (`mvnw` / `mvnw.cmd`)

## Getting Started

### 1. Create the MySQL Database

Ensure MySQL is running locally and create the database:

```sql
CREATE DATABASE studentdb;
```

`application.properties` uses `spring.jpa.hibernate.ddl-auto=update`, so Hibernate will create or update the required tables automatically on startup.

### 2. Configure Environment Variables

Copy `.env.example` to `.env` in the project root and replace the placeholder values with your MySQL and API credentials:

**macOS / Linux:**
```bash
cp .env.example .env
```

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
```

`application.properties` imports `.env` via `spring.config.import=optional:file:.env[.properties]` and reads:
- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`
- `API_USERNAME`
- `API_PASSWORD`

> Keep `.env` local—it is listed in `.gitignore` and should never be committed.

### 3. Run the Application

**macOS / Linux:**
```bash
./mvnw spring-boot:run
```

**Windows (PowerShell / CMD):**
```powershell
.\mvnw.cmd spring-boot:run
```

The server starts on `http://localhost:8081`.

## API Reference

All routes except `GET /hello` require HTTP Basic authentication using `API_USERNAME` and `API_PASSWORD` from `.env`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/hello` | Public health/greeting endpoint |
| `GET` | `/student` | Returns a sample student JSON object |
| `GET` | `/students` | Lists all students |
| `GET` | `/students/{id}` | Retrieves a student and their courses by ID |
| `POST` | `/students` | Creates a new student (auto-generated ID) |
| `PUT` | `/students/{id}` | Updates an existing student's name and email |
| `DELETE` | `/students/{id}` | Deletes a student by ID |
| `GET` | `/students/search/name/{name}` | Finds students matching an exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Finds students whose names contain a keyword |
| `GET` | `/students/search/email/{email}` | Finds students matching an exact email |
| `GET` | `/students/page?page=0&size=5` | Returns a paginated list of students |
| `GET` | `/students/sort/name` | Returns all students sorted by name |
| `GET` | `/courses` | Lists all courses |
| `POST` | `/students/{studentId}/courses` | Adds a course to an existing student |

### Sample Requests (`curl`)

Replace `your_api_username` and `your_api_password` with the values configured in `.env`.

**macOS / Linux:**
```bash
# Public endpoint
curl -i http://localhost:8081/hello

# List all students
curl -i -u your_api_username:your_api_password http://localhost:8081/students

# Create a student
curl -i -u your_api_username:your_api_password \
  -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Aarav Mehta","email":"aarav@example.com"}'

# Get student by ID
curl -i -u your_api_username:your_api_password http://localhost:8081/students/1

# Update a student
curl -i -u your_api_username:your_api_password \
  -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Aarav Sharma","email":"aarav.sharma@example.com"}'

# Add a course to a student
curl -i -u your_api_username:your_api_password \
  -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Enterprise Java","credits":4}'

# Delete a student
curl -i -u your_api_username:your_api_password -X DELETE http://localhost:8081/students/1
```

**Windows (CMD):**
```cmd
curl -i -u your_api_username:your_api_password -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"name\":\"Aarav Mehta\",\"email\":\"aarav@example.com\"}"
```

## Running Tests

The MockMvc test suite boots the Spring context (requires the configured `.env` / MySQL connection):

**macOS / Linux:**
```bash
./mvnw test
```

**Windows (PowerShell):**
```powershell
.\mvnw.cmd test
```
