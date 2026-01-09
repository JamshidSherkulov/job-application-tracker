# 06 — API Design

## Overview

This document defines the **REST API design** for the Job Application Tracker backend.  
The API follows **RESTful principles**, uses **JSON** for data exchange, and is secured using **JWT-based authentication**.

The goal of this design is to provide **clear, consistent, and scalable endpoints** that support current features and future extensions.

---

## API Design Principles

- RESTful resource-based URLs
- Stateless requests
- Proper HTTP methods
- Meaningful HTTP status codes
- DTO-based request and response models
- No direct entity exposure

---

## Base Configuration

### Base URL
```
/api
```

### Authentication
- JWT token required for protected endpoints
- Token sent via HTTP header:

```
Authorization: Bearer <JWT_TOKEN>
```

---

## Authentication APIs

### Register User
**POST** `/api/auth/register`

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "securePassword"
}
```

**Responses**
- `201 Created`
- `400 Bad Request`

---

### Login User
**POST** `/api/auth/login`

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "securePassword"
}
```

**Response**
```json
{
  "token": "jwt-token"
}
```

- `200 OK`
- `401 Unauthorized`

---

## User APIs

### Get Current User
**GET** `/api/users/me`

**Response**
```json
{
  "id": 1,
  "email": "user@example.com"
}
```

---

## Job Application APIs

### Create Job Application
**POST** `/api/applications`

**Request Body**
```json
{
  "companyName": "Example Ltd",
  "jobTitle": "Backend Developer",
  "location": "Remote",
  "applicationDate": "2026-01-10",
  "jobUrl": "https://example.com/job",
  "salaryRange": "£40k–£50k",
  "notes": "Applied via LinkedIn"
}
```

**Response**
- `201 Created`

---

### Get All Applications
**GET** `/api/applications`

**Query Parameters**
- `status`
- `company`
- `sortBy`
- `page`
- `size`

**Response**
```json
[
  {
    "id": 1,
    "companyName": "Example Ltd",
    "jobTitle": "Backend Developer",
    "status": "APPLIED"
  }
]
```

---

### Get Application by ID
**GET** `/api/applications/{id}`

- `200 OK`
- `404 Not Found`

---

### Update Job Application
**PUT** `/api/applications/{id}`

**Request Body**
```json
{
  "jobTitle": "Senior Backend Developer",
  "notes": "Updated after recruiter call"
}
```

- `200 OK`
- `404 Not Found`

---

### Delete Job Application
**DELETE** `/api/applications/{id}`

- `204 No Content`
- `404 Not Found`

---

## Application Status APIs

### Update Application Status
**PATCH** `/api/applications/{id}/status`

**Request Body**
```json
{
  "status": "INTERVIEW"
}
```

- `200 OK`
- `400 Bad Request`

---

### Get Status History
**GET** `/api/applications/{id}/status-history`

---

## Interview APIs

### Add Interview
**POST** `/api/applications/{id}/interviews`

**Request Body**
```json
{
  "type": "TECHNICAL",
  "dateTime": "2026-01-15T14:00",
  "format": "ONLINE",
  "notes": "Java + Spring questions"
}
```

- `201 Created`

---

### Get Interviews
**GET** `/api/applications/{id}/interviews`

---

## Analytics APIs

### Dashboard Summary
**GET** `/api/analytics/summary`

**Response**
```json
{
  "totalApplications": 50,
  "interviews": 10,
  "offers": 2,
  "rejections": 20
}
```

---

### Application Statistics
**GET** `/api/analytics/stats`

---

## Error Response Format

```json
{
  "timestamp": "2026-01-10T12:00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/applications"
}
```

---

## HTTP Status Codes Used

| Code | Meaning |
|----|--------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

---

## Versioning Strategy

- Initial version: v1
- Future versions via URL:
```
/api/v2/...
```

---

## API Documentation

- Swagger / OpenAPI integration planned
- API docs accessible via `/swagger-ui.html`

---

## Document Version

**v1.0**  
Last updated: January 2026
