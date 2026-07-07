<h1 align="center">Hi, I'm Andrii Chyzhov 👋</h1>
<h3 align="center">Junior Java Developer | Spring Boot · REST APIs · PostgreSQL</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white" />
  <img src="https://img.shields.io/badge/Hibernate-59666C?style=flat&logo=hibernate&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/JUnit5-25A162?style=flat&logo=junit5&logoColor=white" />
</p>

I'm a Junior Java Developer without commercial experience yet, building backend systems end-to-end through independent projects — from database design to REST API implementation, authentication, and testing. Currently studying Computer Science (AI track) and completed a Java Spring mentoring program at FoxmindEd.

- 🟢 **Actively looking for my first Junior Java Developer role**
- 🌱 Currently building **[Hansea](#-currently-building-hansea)** — a full e-commerce platform with Redis, Kafka, and event-driven architecture
- 📚 Always learning — quick to pick up new tools and technologies, and enjoy going deep on how things work under the hood
- 💬 Ask me about Spring Boot, REST API design, or JWT/OAuth2 authentication
- 📫 Reach me on [Telegram](https://t.me/The_Andrew_9) or [LinkedIn](http://www.linkedin.com/in/andrii-chyzhov-41031937a)

---

## 🚧 Currently Building: Hansea

A full-stack **e-commerce platform** — the most advanced project in my portfolio, designed to cover the technologies that show up in real production backend systems but don't fit into a simple CRUD API.

**What it does:**
- Three user roles — `CUSTOMER`, `SELLER`, `ADMIN` — each with different permissions
- Product catalog with search, filtering, categories, and images
- Shopping cart stored in **Redis** with TTL (expires after 7 days of inactivity)
- Order lifecycle with a real state machine: `PENDING → CONFIRMED → PAID → SHIPPED → DELIVERED → CANCELLED / REFUNDED`
- **Optimistic locking** on inventory to prevent overselling when multiple customers buy concurrently
- Scheduled auto-cancellation of unpaid orders (`@Scheduled`)
- **Kafka events** — order creation and shipping trigger async notification events
- JWT authentication with access + refresh tokens
- React frontend (Tailwind CSS + shadcn/ui) consuming the API

**Planned stack:**

| Layer | Technology |
|---|---|
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA |
| Database | PostgreSQL, Liquibase, Hibernate |
| Caching | Redis (cart storage) |
| Messaging | Apache Kafka |
| File storage | MinIO |
| Build | Gradle, Lombok, MapStruct |
| Testing | JUnit 5, Mockito, AssertJ, Testcontainers |
| Frontend | React, Tailwind CSS, shadcn/ui |
| Infrastructure | Docker, Docker Compose |

*(In progress — repo: [hansea](https://github.com/chizhiks/hansea))*

---

## 📌 Featured Projects

| Project | Description | Stack |
|---|---|---|
| **[TaskFlow API](https://github.com/chizhiks/taskflow-api)** | Task management REST API with JWT auth, role-based access, and comments | Spring Boot 4, Spring Security, MapStruct, Liquibase, Testcontainers |
| **[Car REST Service](https://github.com/chizhiks/car-rest-service)** | Car dealership inventory API with dynamic filtering and CSV bulk import | Spring Boot, Keycloak (OAuth2/JWT), MapStruct, Testcontainers |
| **[University CMS](https://github.com/chizhiks/university-cms)** | Web-based CMS for university operations with role-based access control | Spring MVC, Spring Security, Thymeleaf, Hibernate |
| **[School Console App](https://github.com/chizhiks/school-console-app)** | Console app for student/group/course management | Spring Boot, Spring Data JPA, Flyway, Testcontainers |
| **[Stock Market Trading](https://github.com/chizhiks/stock_market_trading)** | Real-time market simulation focused on safe concurrency | Java, Multithreading |

---

## 🛠️ Tech Stack

**Core:** Java · Spring Framework (Boot, MVC, Web, Security) · Spring Data JPA · Hibernate · PostgreSQL · REST API · SQL

**Tooling:** Docker · Git · Maven · Gradle · JUnit · Mockito · Testcontainers · Liquibase · Flyway

**Also:** MapStruct · JWT · OAuth2/Keycloak · OpenAPI/Swagger · Thymeleaf · Multithreading · OOP · Design Patterns

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=chizhiks&show_icons=true&theme=default&hide_title=true" alt="chizhiks GitHub stats" />
</p>
