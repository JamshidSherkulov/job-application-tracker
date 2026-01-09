# 07 — Database Schema

## Overview

This document describes the **database schema design** for the Job Application Tracker application.  
The database is designed using **relational principles**, ensuring data integrity, scalability, and efficient querying.

The system uses **PostgreSQL** as the primary database.

---

## Design Principles

- Normalized relational structure
- Clear entity relationships
- Use of foreign keys for data integrity
- Indexed columns for performance
- Audit-friendly timestamps

---

## Entity Relationship Overview

Core entities:
- User
- JobApplication
- Interview
- ApplicationStatusHistory

Relationships:
- One User → Many JobApplications
- One JobApplication → Many Interviews
- One JobApplication → Many Status History records

---

## Tables

### 1. users

Stores user account information.

| Column     | Type         | Constraints |
|------------|--------------|------------|
| id         | BIGSERIAL    | Primary Key |
| email      | VARCHAR(255) | Unique, Not Null |
| password   | VARCHAR(255) | Not Null |
| firstName  | VARCHAR(100) | Not Null |
| lastName   | VARCHAR(100) | Not Null |
| role       | VARCHAR(50)  | Not Null |
| created_at | TIMESTAMP    | Not Null |
| updated_at | TIMESTAMP    | Not Null |

---

### 2. job_applications

Stores job application details.

| Column | Type | Constraints |
|------|----|------------|
| id | BIGSERIAL | Primary Key |
| user_id | BIGINT | FK → users(id) |
| company_name | VARCHAR(255) | Not Null |
| job_title | VARCHAR(255) | Not Null |
| location | VARCHAR(100) | |
| application_date | DATE | Not Null |
| job_url | TEXT | |
| salary_range | VARCHAR(100) | |
| notes | TEXT | |
| current_status | VARCHAR(50) | Not Null |
| created_at | TIMESTAMP | Not Null |
| updated_at | TIMESTAMP | Not Null |

Indexes:
- user_id
- current_status

---

### 3. interviews

Stores interview information per application.

| Column | Type | Constraints |
|------|----|------------|
| id | BIGSERIAL | Primary Key |
| application_id | BIGINT | FK → job_applications(id) |
| interview_type | VARCHAR(50) | Not Null |
| interview_datetime | TIMESTAMP | Not Null |
| interview_format | VARCHAR(50) | |
| notes | TEXT | |
| created_at | TIMESTAMP | Not Null |

Indexes:
- application_id

---

### 4. application_status_history

Tracks status changes over time.

| Column | Type | Constraints |
|------|----|------------|
| id | BIGSERIAL | Primary Key |
| application_id | BIGINT | FK → job_applications(id) |
| status | VARCHAR(50) | Not Null |
| changed_at | TIMESTAMP | Not Null |

Indexes:
- application_id
- status

---

## Entity Relationships Diagram (Textual)

```
User
 └── JobApplication
       ├── Interview
       └── ApplicationStatusHistory
```

---

## Enum Values

### Application Status
- APPLIED
- INTERVIEW
- OFFER
- REJECTED
- WITHDRAWN

### Interview Type
- HR
- TECHNICAL
- FINAL

### Interview Format
- ONLINE
- ONSITE

---

## Constraints & Integrity Rules

- Email must be unique per user
- Applications are always linked to a user
- Interviews cannot exist without an application
- Status history must reflect valid status transitions

---

## Performance Considerations

- Index frequently queried columns
- Pagination for large datasets
- Avoid N+1 queries using proper fetching strategies

---

## Future Database Extensions

- Subscription table for monetization
- Notification table for reminders
- Audit logs for admin actions

---

## Document Version

**v1.0**  
Last updated: January 2026
