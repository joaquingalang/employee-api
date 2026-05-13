# Employee API — Spring Boot Notes

## Project Structure

```
employee-api/
├── pom.xml
└── src/main/
    ├── java/com/joaquingalang/employee_api/
    │   ├── EmployeeApiApplication.java   ← Entry point
    │   ├── Employee.java                 ← Entity / model
    │   ├── EmployeeController.java       ← REST endpoints
    │   ├── EmployeeRepository.java       ← Data access
    │   └── EmployeeService.java          ← Business logic
    └── resources/
        └── application.properties        ← DB & JPA config
```

**Layered architecture:** Controller → Service → Repository → Entity (DB)

---

## Annotations by File

### EmployeeApiApplication.java

| Annotation | What it does |
|---|---|
| `@SpringBootApplication` | Bootstraps the app. Combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan` — Spring auto-configures everything based on classpath |

---

### Employee.java (Entity)

| Annotation | What it does |
|---|---|
| `@Entity` | Tells JPA this class maps to a DB table |
| `@Table(name = "employees")` | Specifies the exact table name; without it, JPA defaults to the class name |
| `@Data` | Lombok — generates getters, setters, `toString()`, `equals()`, `hashCode()` at compile time |
| `@Id` | Marks the primary key field |
| `@GeneratedValue(strategy = GenerationType.IDENTITY)` | DB auto-increments the ID (Oracle uses sequences under the hood) |
| `@Column(nullable = false)` | Adds a NOT NULL constraint to the column; applied to `name`, `department`, and `salary` |

---

### EmployeeController.java (REST Layer)

| Annotation | What it does |
|---|---|
| `@RestController` | Combines `@Controller` + `@ResponseBody` — every method return value is serialized to JSON automatically |
| `@RequestMapping("/api/employees")` | Base path for all endpoints in this controller |
| `@RequiredArgsConstructor` | Lombok — generates a constructor for all `final` fields, which Spring uses for dependency injection (replaces `@Autowired`) |
| `@GetMapping` | Maps `GET /api/employees` |
| `@GetMapping("/{id}")` | Maps `GET /api/employees/{id}` |
| `@PathVariable` | Extracts the `{id}` segment from the URL and binds it to the method parameter |
| `@PostMapping` | Maps `POST /api/employees` |
| `@ResponseStatus(HttpStatus.CREATED)` | Forces the response to return HTTP 201 instead of the default 200 |
| `@RequestBody` | Deserializes the JSON request body into a Java object |
| `@PutMapping("/{id}")` | Maps `PUT /api/employees/{id}` |
| `@DeleteMapping("/{id}")` | Maps `DELETE /api/employees/{id}` |
| `@ResponseStatus(HttpStatus.NO_CONTENT)` | Returns HTTP 204 (success, no body) for deletes |

---

### EmployeeRepository.java (Data Access)

No annotations — it's an interface that extends `JpaRepository<Employee, Long>`.

Spring Data JPA generates the implementation at runtime. You get `findAll()`, `findById()`, `save()`, `deleteById()`, etc. for free.

---

### EmployeeService.java (Business Logic)

| Annotation | What it does |
|---|---|
| `@Service` | Marks this as a Spring-managed service bean — Spring detects it via component scan and makes it available for injection |
| `@RequiredArgsConstructor` | Same as in the controller — Lombok generates the constructor so `EmployeeRepository` gets injected |

---

### EmployeeApiApplicationTests.java (Test)

| Annotation | What it does |
|---|---|
| `@SpringBootTest` | Starts the full application context for integration testing |
| `@Test` | JUnit 5 — marks a method as a test case |

---

## API Endpoints

| Method | Path | Description | HTTP Status |
|---|---|---|---|
| GET | `/api/employees` | List all employees | 200 |
| GET | `/api/employees/{id}` | Get employee by ID | 200 |
| POST | `/api/employees` | Create employee | 201 Created |
| PUT | `/api/employees/{id}` | Update employee | 200 |
| DELETE | `/api/employees/{id}` | Delete employee | 204 No Content |

---

## Configuration (application.properties)

```properties
# Oracle DataSource
spring.datasource.url=jdbc:oracle:thin:@localhost:1522/XEPDB1
spring.datasource.username=system
spring.datasource.password=password
spring.datasource.driver-class-name=oracle.jdbc.OracleDriver

# JPA / Hibernate
spring.jpa.database-platform=org.hibernate.dialect.OracleDialect
spring.jpa.hibernate.ddl-auto=update   # creates/alters tables automatically
spring.jpa.show-sql=true               # logs SQL queries to console

server.port=8080
```

> Oracle runs in Docker on port **1522** (not the default 1521).

---

## Dependencies (pom.xml)

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-data-jpa` | JPA + Hibernate ORM |
| `spring-boot-starter-webmvc` | Spring MVC (REST controllers) |
| `ojdbc11` | Oracle JDBC driver |
| `lombok` | Compile-time code generation (`@Data`, `@RequiredArgsConstructor`) |
| `spring-boot-devtools` | Hot reload during development |

---

## How Dependency Injection Works Here

Spring uses constructor injection (via Lombok's `@RequiredArgsConstructor`):

```
EmployeeController
  └── injects EmployeeService   (final field + @RequiredArgsConstructor)
        └── injects EmployeeRepository   (final field + @RequiredArgsConstructor)
              └── implemented by Spring Data JPA at runtime
```

The `final` keyword on a field + `@RequiredArgsConstructor` tells Lombok to include that field in the generated constructor. Spring sees the constructor and injects the matching bean automatically.
