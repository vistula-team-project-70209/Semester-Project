# Customer Management System - Semester Project

## Team Members

- Mustafa Asim Bal - Student ID: 70209
- Fortune Chibueze Opara - Student ID: 78453

University: Vistula University

## Project Overview

This project is a web-based Customer Management System
developed as a semester team project.

It extends our previous First Java CRUD REST API application
with persistent database storage and improved testing.

## Features

- Create customer records
- View customer records
- Update customer information
- Delete customer records
- Search customers by name through the REST API
- Customer statistics
- Input validation
- Persistent database storage
- Automated testing

## Technologies

- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- HTML, CSS and JavaScript
- Maven
- Git and GitHub

## Architecture

The application consists of a web frontend, REST API,
data access layer and persistent H2 database.

See [Architecture Documentation](doc/architecture.md).

## Installation and Setup

Requirements:

- Compatible Java JDK
- Git

Clone the repository:

```bash
git clone https://github.com/vistula-team-project-70209/Semester-Project.git
cd Semester-Project
```

Start the application on macOS or Linux:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

Open the application:

http://localhost:8080

No external database installation is required.

## REST API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/customers | List customers |
| GET | /api/customers/{id} | Get customer by ID |
| GET | /api/customers?name=Test | Search customers |
| POST | /api/customers | Create customer |
| PUT | /api/customers/{id} | Update customer |
| DELETE | /api/customers/{id} | Delete customer |
| GET | /api/customers/statistics | Customer statistics |

### Example Request

```bash
curl -X POST http://localhost:8080/api/customers \
-H "Content-Type: application/json" \
-d '{"name":"Test Customer","email":"test@example.com"}'
```

Example response:

```json
{
  "id": 1,
  "name": "Test Customer",
  "email": "test@example.com"
}
```

## Persistent Storage

Customer records are stored in a file-based H2 database.

Data remains available after restarting the application.

Local database files are excluded from Git.

## Testing

Run automated tests:

```bash
./mvnw test
```

Automated tests use a separate in-memory H2 database.

Verified results:

- Automated tests: 3 passed
- Failures: 0
- Errors: 0
- Manual REST API checks: 10 passed
- Database persistence after restart: passed

## Screenshots

Final application screenshots will be added after team integration.

## Team Contributions

### Mustafa Asim Bal (70209)

- Project repository preparation
- Persistent H2 database configuration
- Isolated test database configuration
- REST API testing
- Architecture documentation

### Fortune Chibueze Opara (78453)

- Statistics endpoint inherited from the previous project
- New semester project contribution in progress

## Collaboration

Team collaboration is managed through Git branches,
commits and Pull Requests.

Pull Requests:
https://github.com/vistula-team-project-70209/Semester-Project/pulls

## Project Repository

https://github.com/vistula-team-project-70209/Semester-Project

## Deployment

The application can be reproduced locally using
the installation instructions above.

