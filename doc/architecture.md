# System Architecture

The Customer Management System uses a three-layer architecture.

```mermaid
flowchart TD
    A[Web Browser - HTML CSS JavaScript]
    B[Spring Boot REST Controller]
    C[Spring Data JPA Repository]
    D[(Persistent H2 Database)]

    A <-->|HTTP and JSON| B
    B <--> C
    C <--> D
```

## Frontend
Provides a web interface for managing customer records.

## Backend
Java and Spring Boot provide REST API endpoints,
input validation and customer management operations.

## Data Access
Spring Data JPA manages database operations.

## Database
File-based H2 storage preserves customer records
after application restarts.

## Testing
Automated tests use a separate in-memory H2 database
to avoid modifying persistent application data.
