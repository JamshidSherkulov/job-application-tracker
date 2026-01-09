# Job Application Tracker

A **full-stack Job Application Tracker web application** that helps users manage job applications, interviews, and job search progress in one centralized platform.

This project is built as a **portfolio-grade, real-world SaaS-style application**, focusing on clean backend architecture, scalability, and professional development practices.

---

## 🚀 Overview

Job seekers often apply to dozens or hundreds of roles and struggle to track application status, interviews, and follow-ups.

**Job Application Tracker** solves this problem by providing:
- Structured job application tracking
- Interview management
- Status history and analytics
- A clean, secure backend with a modern web frontend

This repository contains the **full-stack implementation** (backend + frontend) along with detailed technical documentation.

---

## ✨ Features

### Core Features (MVP)
- User registration & login (JWT authentication)
- Job application management (CRUD)
- Application status tracking
- Interview scheduling & notes
- Dashboard overview
- Filtering & sorting

### Advanced Features
- Status history tracking
- Analytics & insights
- Dockerized local development

(See full feature list in `docs/03_features.md`)

---

## 🧱 Tech Stack

### Backend
- Java
- Spring Boot
- Spring Security (JWT)
- Spring Data JPA
- PostgreSQL
- Maven

### Frontend
- React (or modern JS framework)
- REST API integration

### DevOps & Tools
- Docker & Docker Compose
- Git & GitHub
- Markdown documentation

---

## 🗂 Project Structure

```
job-application-tracker/
├── backend/        # Spring Boot backend
├── frontend/       # Frontend application
├── docs/           # Technical documentation
├── docker-compose.yml
├── README.md
└── LICENSE
```

---

## 📄 Documentation

Detailed documentation is available in the [`docs/`](docs) folder:

- 📘 [Project Overview](docs/01_project_overview.md)
- 🧠 [System Design](docs/02_system_design.md)
- ✨ [Features](docs/03_features.md)
- 🧩 [User Stories](docs/04_user_stories.md)
- 🏗️ [Architecture](docs/05_architecture.md)
- 🔌 [API Design](docs/06_api_design.md)
- 🗄️ [Database Schema](docs/07_database_schema.md)
- 🛠️ [Development Plan](docs/08_development_plan.md)

This documentation reflects **real-world engineering standards**.

---

## 🔐 Security

- JWT-based authentication
- Stateless backend
- Role-based access (USER, future ADMIN)
- No sensitive credentials committed to the repository

---

## 🐳 Running Locally (Docker)

### Prerequisites
- Docker
- Docker Compose

### Start the application
```bash
docker-compose up --build
```

The backend and database will start automatically.

---

## 🛠 Running Locally (Without Docker)

### Backend
```bash
cd backend
mvn spring-boot:run
```

### Frontend
```bash
cd frontend
npm install
npm start
```

---

## 📈 Future Improvements

- Email reminders & notifications
- Subscription plans & monetization
- Export reports (CSV / PDF)
- Admin dashboard
- Cloud deployment

---

## 🎯 Project Purpose

This project is built for:
- Demonstrating backend & full-stack skills
- Practicing clean architecture and API design
- Serving as a foundation for a real SaaS product

It is **not a tutorial project**, but a production-oriented application.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Jamshid Sherkulov**  
Computer Science Student | Backend Engineer  
GitHub: https://github.com/JamshidSherkulov
