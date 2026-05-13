# Spring Boot + Oracle: Beginner's Guide

Build a simple **Employee CRUD REST API** — create, read, update, and delete employees via HTTP endpoints backed by an Oracle database.

---

## Prerequisites

Before writing any code, install the following:

1. **Java 17+** — [adoptium.net](https://adoptium.net)
   - Verify: `java -version`
2. **Maven 3.8+** — [maven.apache.org](https://maven.apache.org/download.cgi)
   - Verify: `mvn -version`
3. **Oracle Database** (choose one):
   - **Oracle XE (Express Edition)** — free, local install: [oracle.com/database/technologies/xe-downloads.html](https://www.oracle.com/database/technologies/xe-downloads.html)
   - **Docker (recommended for simplicity)**:
     ```bash
     docker run -d -p 1521:1521 -e ORACLE_PASSWORD=password gvenzl/oracle-xe
     ```
4. **IDE** — IntelliJ IDEA (Community is free) or VS Code with the Java Extension Pack
5. **Postman or curl** — for testing your API

---

## Step 1: Create the Spring Boot Project

Go to [start.spring.io](https://start.spring.io) and configure:

| Field | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.2.x (latest stable) |
| Group | `com.example` |
| Artifact | `employee-api` |
| Packaging | Jar |
| Java | 17 |

**Add these dependencies:**
- Spring Web
- Spring Data JPA
- Oracle Driver (search "oracle")
- Spring Boot DevTools (optional, auto-restarts on changes)
- Lombok (reduces boilerplate getters/setters)

Click **Generate**, unzip, and open in your IDE.

---

## Step 2: Configure the Oracle Connection

Edit `src/main/resources/application.properties`:

```properties
# Oracle DataSource
spring.datasource.url=jdbc:oracle:thin:@localhost:1521/XEPDB1
spring.datasource.username=system
spring.datasource.password=password
spring.datasource.driver-class-name=oracle.jdbc.OracleDriver

# JPA / Hibernate
spring.jpa.database-platform=org.hibernate.dialect.OracleDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# App port
server.port=8080
```

> **Note:** `ddl-auto=update` tells Hibernate to auto-create or update tables from your Java classes. Great for development — use `validate` or `none` in production.

---

## Step 3: Create the Employee Entity

Create `src/main/java/com/example/employeeapi/Employee.java`:

```java
package com.example.employeeapi;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Table(name = "employees")
@Data  // Lombok: generates getters, setters, equals, hashCode, toString
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String department;

    @Column(nullable = false)
    private Double salary;
}
```

**What's happening here:**
- `@Entity` — marks this class as a database table
- `@Table(name = "employees")` — sets the table name in Oracle
- `@Id` + `@GeneratedValue` — auto-incrementing primary key
- `@Column(nullable = false)` — maps to a NOT NULL column

---

## Step 4: Create the Repository

Create `src/main/java/com/example/employeeapi/EmployeeRepository.java`:

```java
package com.example.employeeapi;

import org.springframework.data.jpa.repository.JpaRepository;

public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // JpaRepository gives you findAll, findById, save, deleteById for free
}
```

That's the entire file. Spring Data JPA generates the SQL implementation at runtime.

---

## Step 5: Create the Service Layer

Create `src/main/java/com/example/employeeapi/EmployeeService.java`:

```java
package com.example.employeeapi;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import java.util.List;

@Service
@RequiredArgsConstructor  // Lombok: generates constructor for final fields (used for DI)
public class EmployeeService {

    private final EmployeeRepository repository;

    public List<Employee> findAll() {
        return repository.findAll();
    }

    public Employee findById(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new RuntimeException("Employee not found: " + id));
    }

    public Employee create(Employee employee) {
        return repository.save(employee);
    }

    public Employee update(Long id, Employee updated) {
        Employee existing = findById(id);
        existing.setName(updated.getName());
        existing.setDepartment(updated.getDepartment());
        existing.setSalary(updated.getSalary());
        return repository.save(existing);
    }

    public void delete(Long id) {
        repository.deleteById(id);
    }
}
```

---

## Step 6: Create the REST Controller

Create `src/main/java/com/example/employeeapi/EmployeeController.java`:

```java
package com.example.employeeapi;

import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/employees")
@RequiredArgsConstructor
public class EmployeeController {

    private final EmployeeService service;

    @GetMapping
    public List<Employee> getAll() {
        return service.findAll();
    }

    @GetMapping("/{id}")
    public Employee getById(@PathVariable Long id) {
        return service.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Employee create(@RequestBody Employee employee) {
        return service.create(employee);
    }

    @PutMapping("/{id}")
    public Employee update(@PathVariable Long id, @RequestBody Employee employee) {
        return service.update(id, employee);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

**HTTP → Method mapping:**
| HTTP Method | Endpoint | Action |
|---|---|---|
| GET | `/api/employees` | List all employees |
| GET | `/api/employees/{id}` | Get one employee |
| POST | `/api/employees` | Create an employee |
| PUT | `/api/employees/{id}` | Update an employee |
| DELETE | `/api/employees/{id}` | Delete an employee |

---

## Step 7: Run the Application

```bash
mvn spring-boot:run
```

Spring Boot will:
1. Connect to Oracle
2. Auto-create the `employees` table
3. Start the server on `http://localhost:8080`

---

## Step 8: Test the API with Postman

Open Postman and test each endpoint in this order:

---

### 1. Create an Employee — POST

| Field | Value |
|---|---|
| Method | `POST` |
| URL | `http://localhost:8080/api/employees` |
| Body tab | `raw` → `JSON` |

**Body:**
```json
{
  "name": "Alice",
  "department": "Engineering",
  "salary": 85000
}
```

Expected response: `201 Created` + the employee object with an `id` assigned by Oracle.

---

### 2. Get All Employees — GET

| Field | Value |
|---|---|
| Method | `GET` |
| URL | `http://localhost:8080/api/employees` |

No body needed. Expected response: `200 OK` + JSON array of all employees.

---

### 3. Get One Employee — GET

| Field | Value |
|---|---|
| Method | `GET` |
| URL | `http://localhost:8080/api/employees/1` |

Replace `1` with a real id from the create response. Expected response: `200 OK` + single employee object.

---

### 4. Update an Employee — PUT

| Field | Value |
|---|---|
| Method | `PUT` |
| URL | `http://localhost:8080/api/employees/1` |
| Body tab | `raw` → `JSON` |

**Body:**
```json
{
  "name": "Alice Smith",
  "department": "Engineering",
  "salary": 90000
}
```

Expected response: `200 OK` + the updated employee object.

---

### 5. Delete an Employee — DELETE

| Field | Value |
|---|---|
| Method | `DELETE` |
| URL | `http://localhost:8080/api/employees/1` |

No body needed. Expected response: `204 No Content` (empty body — this is correct).

---

### Common Errors

| Error | Cause | Fix |
|---|---|---|
| `connect ECONNREFUSED` | App is not running | Run `mvn spring-boot:run` and check the console for errors |
| `404 Not Found` | Wrong URL or controller not registered | Check that `EmployeeController` is `public class`, not `private class` |
| `500 Internal Server Error` | Database issue or null field | Check the terminal — Hibernate prints the error there |

---

## Project Structure (Final)

```
employee-api/
├── src/main/java/com/example/employeeapi/
│   ├── EmployeeApiApplication.java   ← generated main class
│   ├── Employee.java                 ← database entity
│   ├── EmployeeRepository.java       ← data access layer
│   ├── EmployeeService.java          ← business logic
│   └── EmployeeController.java       ← HTTP endpoints
├── src/main/resources/
│   └── application.properties        ← Oracle config
└── pom.xml                           ← dependencies
```

---

## Key Concepts to Understand

| Concept | What it is |
|---|---|
| **Bean** | An object managed by the Spring container |
| **@Service, @Repository, @RestController** | Annotations that register classes as beans |
| **Dependency Injection** | Spring wires beans together automatically via constructors |
| **JPA / Hibernate** | The bridge between Java objects and database rows |
| **Entity** | A Java class mapped to a database table |
| **Repository** | Interface that Spring implements to handle DB queries |

---

## Next Steps (after you get this working)

1. **Add validation** — `@NotBlank`, `@Min` annotations with `spring-boot-starter-validation`
2. **Add exception handling** — `@ControllerAdvice` for clean error responses
3. **Add pagination** — `repository.findAll(Pageable pageable)`
4. **Write tests** — `@SpringBootTest`, `@DataJpaTest`
5. **Explore Oracle-specific features** — sequences, stored procedures, views via JPA
