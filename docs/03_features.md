# 03 — Features

## Overview

This document outlines the **functional features** of the Job Application Tracker web application.  
Features are grouped into **MVP (core)**, **enhanced**, and **future** phases to support fast development while keeping the system scalable.

---

## MVP Features (Core Functionality)

These features form the **minimum viable product** and are sufficient for a complete, usable application.

### 1. User Authentication & Authorization
- User registration
- User login
- JWT-based authentication
- Secure password hashing
- Logout via token expiration
- Role support (USER)

---

### 2. Job Application Management
- Create a job application
- Update a job application
- Delete a job application
- View all job applications

**Job Application Fields**
- Company name
- Job title
- Job location (remote / onsite / hybrid)
- Application date
- Job posting URL
- Salary range (optional)
- Notes

---

### 3. Application Status Tracking
- Application statuses:
  - Applied
  - Interview
  - Offer
  - Rejected
  - Withdrawn
- Update application status at any time
- Current status visible in application list

---

### 4. Dashboard Overview
- Total number of applications
- Applications grouped by status
- Recently added applications
- Upcoming interviews

---

### 5. Filtering & Sorting
- Filter applications by status
- Filter by company name
- Sort by:
  - Application date
  - Company name

---

## Enhanced Features (After MVP)

These features improve usability and provide **additional value**.

### 6. Interview Management
- Add multiple interview rounds per application
- Interview types:
  - HR
  - Technical
  - Final
- Interview date and time
- Interview format (online / onsite)
- Interview notes

---

### 7. Status History Tracking
- Track all application status changes
- Store timestamped status history
- View application progress over time

---

### 8. Notes & Attachments
- Detailed notes per application
- Interview feedback notes
- Store CV version references
- Store cover letter references

---

### 9. Analytics & Insights
- Applications per week/month
- Interview-to-offer ratio
- Rejection rate
- Average response time

---

## Advanced & Future Features

These features are **out of scope for the initial release**, but the system is designed to support them.

### 10. Notifications & Reminders
- Email follow-up reminders
- Interview reminders
- Custom reminder scheduling

---

### 11. Export & Reporting
- Export applications to CSV
- Export analytics to PDF
- Download interview reports

---

### 12. Subscription & Monetization
- Free tier with limited applications
- Paid tier with:
  - Unlimited applications
  - Advanced analytics
  - Export functionality
- Subscription management

---

### 13. Admin Features
- Admin dashboard
- User management
- Usage analytics
- Feature access control

---

## Non-Functional Features

- Secure API access
- Input validation
- Error handling
- Pagination for large datasets
- Performance optimization
- Scalability-ready architecture

---

## Feature Roadmap Summary

| Phase | Focus |
|-----|------|
| MVP | Core tracking & authentication |
| Enhanced | Interviews, analytics, history |
| Future | Monetization, notifications, admin |

---

## Document Version

**v1.0**  
Last updated: January 2026
