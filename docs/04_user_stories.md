# 04 — User Stories

## Overview

This document defines the **user stories** for the Job Application Tracker web application.  
User stories describe the system from the **end-user’s perspective**, focusing on real-world needs rather than technical implementation.

They are grouped by feature area and follow the format:

> **As a [user], I want [goal], so that [benefit].**

---

## User Roles

### Primary Role
- **USER** – A job seeker using the platform to manage applications and interviews

### Future Role
- **ADMIN** – Manages users and platform configuration (future scope)

---

## Authentication & Account Management

### US-01: User Registration
**As a user**, I want to create an account  
**so that** I can securely access and manage my job applications.

**Acceptance Criteria**
- User can register with email and password
- Passwords are securely stored
- Duplicate email registration is prevented

---

### US-02: User Login
**As a user**, I want to log into my account  
**so that** I can access my saved job application data.

**Acceptance Criteria**
- Valid credentials allow login
- Invalid credentials return an error
- JWT token is issued on successful login

---

### US-03: User Logout
**As a user**, I want to log out  
**so that** my session is securely terminated.

---

## Job Application Management

### US-04: Create Job Application
**As a user**, I want to add a job application  
**so that** I can track where I have applied.

**Acceptance Criteria**
- Required fields must be provided
- Application is linked to the logged-in user
- Application is saved successfully

---

### US-05: View Job Applications
**As a user**, I want to view all my job applications  
**so that** I can easily monitor my job search progress.

---

### US-06: Update Job Application
**As a user**, I want to update a job application  
**so that** I can keep my information accurate.

---

### US-07: Delete Job Application
**As a user**, I want to delete a job application  
**so that** I can remove irrelevant or withdrawn applications.

---

## Application Status Tracking

### US-08: Update Application Status
**As a user**, I want to update the status of a job application  
**so that** I know the current stage of each application.

**Statuses**
- Applied
- Interview
- Offer
- Rejected
- Withdrawn

---

### US-09: View Status History
**As a user**, I want to view the status history of an application  
**so that** I can understand how my application progressed.

---

## Interview Management

### US-10: Add Interview
**As a user**, I want to add interview details  
**so that** I can track interview stages.

---

### US-11: View Interviews
**As a user**, I want to view scheduled interviews  
**so that** I don’t miss important dates.

---

### US-12: Add Interview Notes
**As a user**, I want to add interview notes  
**so that** I can review feedback and improve future performance.

---

## Dashboard & Analytics

### US-13: View Dashboard Overview
**As a user**, I want to see a dashboard summary  
**so that** I can quickly understand my job search status.

---

### US-14: View Analytics
**As a user**, I want to view analytics  
**so that** I can evaluate my job application performance.

Examples:
- Applications per month
- Interview success rate
- Offer conversion rate

---

## Filtering & Organization

### US-15: Filter Applications
**As a user**, I want to filter applications  
**so that** I can quickly find specific records.

---

### US-16: Sort Applications
**As a user**, I want to sort applications  
**so that** I can organize them by date or company.

---

## Notifications & Reminders (Future)

### US-17: Receive Follow-Up Reminders
**As a user**, I want to receive follow-up reminders  
**so that** I don’t forget to follow up on applications.

---

### US-18: Interview Reminders
**As a user**, I want to receive interview reminders  
**so that** I attend interviews on time.

---

## Monetization (Future)

### US-19: Upgrade Subscription
**As a user**, I want to upgrade my subscription  
**so that** I can access premium features.

---

## User Stories Summary

| Area | Stories |
|----|-------|
| Authentication | US-01 – US-03 |
| Applications | US-04 – US-07 |
| Status Tracking | US-08 – US-09 |
| Interviews | US-10 – US-12 |
| Dashboard & Analytics | US-13 – US-14 |
| Organization | US-15 – US-16 |
| Future Features | US-17 – US-19 |

---

## Document Version

**v1.0**  
Last updated: January 2026
