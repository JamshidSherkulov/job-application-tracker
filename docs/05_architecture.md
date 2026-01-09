# 05 — Architecture

## Overview

This document describes the **overall architecture** of the Job Application Tracker web application.  
The architecture is designed to be **modular, scalable, secure, and easy to maintain**, following modern backend and full-stack best practices.

The system is implemented as a **monolithic full-stack application** with a clean internal separation of concerns, making it suitable for future scaling or microservice extraction if needed.

---

## Architectural Style

The application follows a combination of:

- **Client–Server Architecture**
- **Layered Architecture (Backend)**
- **RESTful API Design**
- **Stateless Authentication**

This approach balances **simplicity for fast development** with **professional-grade structure**.

---

## High-Level System Architecture

```
+-------------------+
|    Web Browser    |
|  (Frontend App)   |
+---------+---------+
          |
          | HTTPS (REST API / JSON)
          |
+---------v---------+
| Spring Boot API   |
| (Backend Server)  |
+---------+---------+
          |
          | JPA / Hibernate
          |
+---------v---------+
| PostgreSQL DB     |
| (Relational Data) |
+-------------------+
```

---

## Frontend Architecture

### Responsibilities
- User interface rendering
- User interaction handling
- API communication with backend
- Client-side routing and state management

### Characteristics
- Consumes REST APIs
- Stateless (no business logic)
- Handles authentication tokens securely

---

## Backend Architecture

The backend is the **core of the system**, responsible for business logic and data management.

### Backend Components

#### 1. Controllers
- Expose REST endpoints
- Validate incoming requests
- Return standardized responses

#### 2. Services
- Contain business rules
- Coordinate workflows
- Enforce application logic

#### 3. Repositories
- Handle persistence logic
- Communicate with the database
- Use Spring Data JPA

#### 4. Domain Models
- Entities
- Enums
- Value objects

---

## Authentication Architecture

### JWT-Based Security

The application uses **JSON Web Tokens (JWT)** for authentication.

#### Flow
1. User logs in with credentials
2. Backend validates credentials
3. JWT token is issued
4. Token is sent with each request
5. Backend validates token on every request

```
Client → Login → JWT Issued → API Requests → Token Validation
```

### Benefits
- Stateless authentication
- Scalable across multiple instances
- Secure and industry-standard

---

## Data Architecture

### Database Design
- Relational database (PostgreSQL)
- Normalized schema
- Indexed foreign keys

### Core Entities
- User
- JobApplication
- Interview
- ApplicationStatusHistory

Each entity is linked using proper relationships to ensure data integrity.

---

## API Architecture

### Design Principles
- RESTful endpoints
- Resource-oriented URLs
- Clear HTTP methods
- DTO-based input/output
- Consistent error responses

Example:
```
GET    /api/applications
POST   /api/applications
PUT    /api/applications/{id}
DELETE /api/applications/{id}
```

---

## Error Handling Architecture

- Centralized exception handling
- Custom business exceptions
- Validation error responses
- Proper HTTP status codes

---

## Scalability & Extensibility

The architecture supports:
- Horizontal scaling (stateless backend)
- Feature modularization
- Easy extraction into microservices
- Future integrations (notifications, payments)

---

## Deployment Architecture (Local Development)

The application supports **Docker-based local deployment**:

- Backend container
- PostgreSQL container
- Docker Compose orchestration

This ensures consistent development environments.

---

## Architectural Decisions Summary

| Decision | Reason |
|------|------|
| Monolithic backend | Faster development |
| Layered architecture | Maintainability |
| REST APIs | Simplicity & compatibility |
| JWT auth | Stateless & scalable |
| PostgreSQL | Reliability & consistency |

---

## Future Architectural Enhancements

- Microservices extraction (if required)
- API Gateway
- Caching layer (Redis)
- Asynchronous messaging

---

## Document Version

**v1.0**  
Last updated: January 2026
