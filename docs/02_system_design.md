# 02 — System Design

## Overview

This document describes the **system design** of the Job Application Tracker web application.  
The system is designed following **clean architecture principles**, with a strong focus on scalability, security, and maintainability.

The application follows a **client–server architecture**, where the frontend communicates with the backend via RESTful APIs.

---

## High-Level Architecture

The system consists of three main layers:

1. **Frontend (Client)**
2. **Backend (API Server)**
3. **Database (Persistence Layer)**

```
[ Browser / Frontend ]
          |
          | HTTP (REST APIs, JSON)
          v
[ Spring Boot Backend ]
          |
          | JPA / Hibernate
          v
[ PostgreSQL Database ]
```

---

## Backend Architecture

The backend is implemented using **Java Spring Boot** and follows a **layered architecture**.

### Backend Layers

1. **Controller Layer**
   - Handles HTTP requests and responses
   - Exposes REST endpoints
   - Performs request validation

2. **Service Layer**
   - Contains business logic
   - Handles workflows (e.g. application status changes)
   - Acts as a bridge between controllers and repositories

3. **Repository Layer**
   - Handles database access
   - Uses Spring Data JPA
   - Encapsulates persistence logic

4. **Domain Layer**
   - Entity definitions
   - Core business models
   - Enums (status types, roles)

---

## Package Structure (Backend)

```
backend/
└── src/main/java/com/yourname/jobtracker/
    ├── auth/
    │   ├── controller/
    │   ├── service/
    │   ├── dto/
    │   └── security/
    │
    ├── user/
    │   ├── controller/
    │   ├── service/
    │   ├── repository/
    │   └── entity/
    │
    ├── application/
    │   ├── controller/
    │   ├── service/
    │   ├── repository/
    │   └── entity/
    │
    ├── interview/
    │   ├── controller/
    │   ├── service/
    │   ├── repository/
    │   └── entity/
    │
    ├── analytics/
    │   ├── service/
    │   └── dto/
    │
    └── common/
        ├── exception/
        ├── config/
        └── util/
```

This structure ensures:
- Clear separation of concerns
- High testability
- Easy feature expansion

---

## Authentication & Security Design

### Authentication
- JWT-based authentication
- Stateless backend
- Secure password hashing

### Authorization
- Role-based access control (RBAC)
- Roles:
  - USER
  - ADMIN (future extension)

### Security Flow
```
User Login
   ↓
JWT Token Issued
   ↓
Token sent in Authorization header
   ↓
JWT Filter validates token
   ↓
Request allowed or rejected
```

---

## Data Flow Example

### Create Job Application Flow

1. User sends request to create application
2. Controller validates input
3. Service applies business rules
4. Repository persists data
5. Response returned to client

```
Frontend → Controller → Service → Repository → Database
```

---

## Database Design (High-Level)

The system uses a **relational database** (PostgreSQL).

Core entities:
- User
- JobApplication
- Interview
- ApplicationStatusHistory

Relationships:
- One User → Many Job Applications
- One Job Application → Many Interviews
- One Job Application → Many Status Records

(Detailed schema is documented in `07_database_schema.md`.)

---

## API Design Principles

- RESTful endpoints
- Resource-based URLs
- HTTP status codes
- DTO-based request/response models
- No entity exposure to clients

Example:
```
POST   /api/applications
GET    /api/applications
PUT    /api/applications/{id}
DELETE /api/applications/{id}
```

---

## Error Handling Strategy

- Centralized exception handling
- Meaningful error responses
- Proper HTTP status codes
- Validation error reporting

---

## Scalability Considerations

The system is designed to support:
- Stateless horizontal scaling
- Database indexing
- Caching (future)
- Microservice extraction (future)

---

## Deployment Design (Local)

The application supports Docker-based local deployment:

- Backend container
- PostgreSQL container
- Docker Compose orchestration

---

## Non-Functional Requirements

- Security
- Maintainability
- Performance
- Extensibility
- Readability

---

## Document Version

**v1.0**  
Last updated: January 2026
