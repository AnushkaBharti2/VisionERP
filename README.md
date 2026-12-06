
# VisionERP

### AI-Enabled Enterprise Resource Planning Platform

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&height=210&color=0:07111f,35:102a43,70:1d4ed8,100:6d28d9&text=VisionERP&fontColor=ffffff&fontSize=58&fontAlignY=42&desc=AI-Enabled%20Enterprise%20Resource%20Planning%20Platform&descAlignY=66&descSize=17&animation=fadeIn" width="100%" alt="VisionERP banner"/><p>
  <strong>A modular enterprise platform for people, operations, attendance, visitors, analytics and AI-assisted workflows.</strong>
</p><p>
  <a href="https://github.com/AnushkaBharti2/VisionERP"><img src="https://img.shields.io/badge/Project-VisionERP-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="VisionERP"/></a>
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=for-the-badge&logo=react&logoColor=white" alt="React and TypeScript"/>
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p><p>
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-technology-stack">Tech Stack</a> •
  <a href="#-getting-started">Setup</a> •
  <a href="#-api-reference">API</a> •
  <a href="#-roadmap">Roadmap</a>
</p></div>01 /
🚀 Project Overview

VisionERP is an AI-enabled Enterprise Resource Planning platform designed to bring essential organizational workflows into one system.

It combines a React + TypeScript frontend, a Java Spring Boot backend, PostgreSQL persistence, and a separate Python-based computer-vision service. The platform brings together employee and department management, attendance, visitor registration, dashboard analytics, notifications, audit logging, and an extensible AI-assistant layer.

The project is structured as a modular, multi-service application, with clear boundaries between the user interface, enterprise business logic, data persistence, and AI/vision capabilities.
At a glance
Layer	Implementation
Web application	React, TypeScript, Vite
Enterprise API	Java 21, Spring Boot
Security	Spring Security, JWT, role-based access control
Persistence	PostgreSQL, Spring Data JPA, Hibernate
Schema migrations	Flyway
AI / vision service	Python, FastAPI, OpenCV, NumPy
Real-time communication	Spring WebSocket, STOMP
API documentation	Springdoc OpenAPI / Swagger
Containerization	Docker, Docker Compose
CI	GitHub Actions


✨ Key Features

<table>
<tr>
<td width="50%" valign="top">🔐 Authentication & Authorization
- JWT-based stateless authentication
- Role-based access control
- Protected REST endpoints
- Password hashing
- Environment-based secret configuration
</td>
<td width="50%" valign="top">👥 Employee & Department Management
- Employee record management
- Employee code, email and role details
- Department association
- Employment status tracking
- Centralized organizational records
</td>
</tr>
<tr>
<td width="50%" valign="top">🕒 Attendance Management
- Employee check-in workflow
- Attendance status and timestamp
- Attendance source tracking
- Employee-linked attendance records
- Attendance audit logging
</td>
<td width="50%" valign="top">🧑‍💼 Visitor Management
- Visitor registration
- Visitor information management
- Host employee association
- Visit tracking
</td>
</tr>
<tr>
<td width="50%" valign="top">📊 Dashboard & Analytics
- Employee statistics
- Department statistics
- Attendance overview
- Visitor information
- Activity overview
</td>
<td width="50%" valign="top">🔔 Real-Time Notifications
- WebSocket communication
- STOMP messaging
- Foundation for event-driven UI updates
</td>
</tr>
<tr>
<td width="50%" valign="top">🤖 AI Assistant
- Deterministic intent routing
- Backend tool execution
- Enterprise-data query workflows
- Extensible design for future LLM integration
</td>
<td width="50%" valign="top">👁️ Computer Vision Service
- Face detection
- Image-quality analysis
- SHA-256 image hashing
- Dedicated FastAPI endpoints
</td>
</tr>
</table>Auditability
Important enterprise operations can be recorded with details such as the acting user, action, affected entity, entity ID, timestamp, and relevant operation details. This creates a traceable record of system activity.
Implementation note: The current AI assistant uses deterministic intent routing and backend tools; it does not currently call a live external LLM. The computer-vision service performs face detection and image analysis, not biometric identity recognition.
🏗️ 03. Architecture

VisionERP uses a separated frontend, backend, database, and AI-service architecture.
```mermaid
flowchart TB
    USER(["User / Administrator"])

    subgraph CLIENT["Presentation Layer"]
      WEB["React + TypeScript<br/>Vite UI"]
    end

    subgraph CORE["Enterprise Application Layer"]
      API["Spring Boot REST API"]
      AUTH["Spring Security<br/>JWT + RBAC"]
      DOMAIN["Business Modules<br/>Employees · Departments<br/>Attendance · Visitors"]
      EVENTS["WebSocket / STOMP<br/>Notifications"]
      AUDIT["Audit Logging"]
    end

    subgraph DATA["Persistence Layer"]
      DB[("PostgreSQL")]
      MIG["Flyway Migrations"]
    end

    subgraph AI["AI & Vision Layer"]
      FAST["FastAPI Service"]
      CV["OpenCV · NumPy<br/>Image / Vision Analysis"]
      ASSIST["Intent Routing<br/>Backend Tools"]
    end

    USER --> WEB
    WEB <-->|"HTTPS / REST"| API
    WEB <-->|"WebSocket"| EVENTS
    API --> AUTH
    AUTH --> DOMAIN
    DOMAIN --> DB
    DOMAIN --> AUDIT
    AUDIT --> DB
    MIG --> DB
    API <-->|"HTTP integration"| FAST
    FAST --> CV
    API --> ASSIST
    ASSIST --> DOMAIN

    classDef user fill:#172554,stroke:#60a5fa,color:#fff,stroke-width:2px;
    classDef frontend fill:#164e63,stroke:#22d3ee,color:#fff;
    classDef backend fill:#312e81,stroke:#a78bfa,color:#fff;
    classDef database fill:#064e3b,stroke:#34d399,color:#fff;
    classDef ai fill:#713f12,stroke:#fbbf24,color:#fff;
    class USER user;
    class WEB frontend;
    class API,AUTH,DOMAIN,EVENTS,AUDIT backend;
    class DB,MIG database;
    class FAST,CV,ASSIST ai;
```
Request lifecycle
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as React Frontend
    participant API as Spring Boot API
    participant SEC as Spring Security
    participant DB as PostgreSQL
    participant AI as FastAPI Service

    User->>UI: Initiate an operation
    UI->>API: Send REST request
    API->>SEC: Validate JWT and permissions
    SEC-->>API: Authorization result
    API->>DB: Read or update enterprise data
    DB-->>API: Return persisted result
    opt Vision-related operation
        API->>AI: Send image-analysis request
        AI-->>API: Return vision-analysis result
    end
    API-->>UI: Return structured response
    UI-->>User: Render result
```
The sequence diagram illustrates the system's architectural boundaries. The optional vision call applies only to workflows that use the AI service.
AI assistant workflow
```mermaid
flowchart TD
    A(["User query"]) --> B["AI Assistant"]
    B --> C["Intent Detection"]
    C --> D{"Recognized intent?"}
    D -->|Yes| E["Select backend tool"]
    E --> F["Retrieve enterprise data"]
    F --> G["Format response"]
    G --> H(["Return result"])
    D -->|No| I["Fallback / unsupported intent"]
    I --> H

    classDef input fill:#172554,stroke:#60a5fa,color:#fff;
    classDef logic fill:#312e81,stroke:#a78bfa,color:#fff;
    classDef data fill:#064e3b,stroke:#34d399,color:#fff;
    classDef output fill:#164e63,stroke:#22d3ee,color:#fff;
    class A input;
    class B,C,D,E,I logic;
    class F data;
    class G,H output;
```
The assistant is intentionally separated from the business APIs. This provides an extension point for future LLM integration without coupling the core ERP workflows to a particular model provider.

🛠️ 04. Technology Stack

<div align="center">Frontend
<img src="https://skillicons.dev/icons?i=react,ts,vite,html,css" alt="React TypeScript Vite HTML CSS"/>Backend
<img src="https://skillicons.dev/icons?i=java,spring,maven" alt="Java Spring Maven"/>Data & AI
<img src="https://skillicons.dev/icons?i=postgres,python,opencv" alt="PostgreSQL Python OpenCV"/>DevOps & Tooling
<img src="https://skillicons.dev/icons?i=docker,github,githubactions,git" alt="Docker GitHub GitHub Actions Git"/></div>Technology	Responsibility
React	Component-based user interface
TypeScript	Static typing for frontend code
Vite	Frontend development and build tooling
Axios	HTTP communication
Recharts	Dashboard data visualization
Lucide	Interface icons
Java 21	Enterprise backend language
Spring Boot	REST API and application framework
Spring Security	Authentication and authorization
JWT	Stateless authentication tokens
Spring Data JPA / Hibernate	ORM and persistence
PostgreSQL	Relational database
Flyway	Version-controlled database migrations
WebSocket / STOMP	Real-time messaging
Springdoc OpenAPI	API specification and Swagger UI
Python / FastAPI	Independent AI-service API
OpenCV / NumPy	Computer-vision and numerical operations
Pydantic	AI-service data validation
Docker Compose	Multi-service local orchestration
GitHub Actions	Continuous integration checks


📂 05. Repository Structure

VisionERP/
│
├── .github/
│   └── workflows/              # CI workflows
│
├── ai-service/
│   ├── app/                     # FastAPI application
│   ├── requirements.txt         # Python dependencies
│   └── Dockerfile
│
├── backend/
│   ├── src/
│   │   ├── main/                # Spring Boot application
│   │   └── test/                # Backend tests
│   ├── pom.xml                  # Maven configuration
│   └── Dockerfile
│
├── docs/
│   └── diagrams/                # Architecture diagrams
│
├── frontend/
│   ├── src/                     # React application source
│   ├── package.json
│   └── vite.config.*
│
├── scripts/                     # Utility scripts
│
├── .env.example
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── docker-compose.yml
└── README.md

⚙️ 06. Getting Started

Prerequisites
Install the following before running the project locally:
Dependency	Version / Requirement
Java	21+
Maven	3.9+
Node.js	Installed
npm	Installed
Python	3.12+
PostgreSQL	Installed and running
Git	Installed
Docker	Optional


1. Clone the repository
git clone https://github.com/AnushkaBharti2/VisionERP.git
cd VisionERP
2. Create the PostgreSQL database
Open PostgreSQL and execute:
CREATE DATABASE visionerp;
Configure the backend environment variables.

Windows PowerShell
$env:SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/visionerp"
$env:SPRING_DATASOURCE_USERNAME="postgres"
$env:SPRING_DATASOURCE_PASSWORD="your-postgres-password"

$env:JWT_SECRET="your-32-character-or-longer-secret"

$env:SEED_ADMIN_EMAIL="admin@visionerp.local"
$env:SEED_ADMIN_PASSWORD="your-admin-password"

$env:VISIONERP_ALLOWED_ORIGINS="http://localhost:5173"
Linux / macOS
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/visionerp"
export SPRING_DATASOURCE_USERNAME="postgres"
export SPRING_DATASOURCE_PASSWORD="your-postgres-password"

export JWT_SECRET="your-32-character-or-longer-secret"

export SEED_ADMIN_EMAIL="admin@visionerp.local"
export SEED_ADMIN_PASSWORD="your-admin-password"

export VISIONERP_ALLOWED_ORIGINS="http://localhost:5173"
Never commit real passwords, JWT secrets, API keys, or other credentials to Git.

3. Start the Spring Boot backend
Open a terminal:
cd backend
mvn spring-boot:run
Backend URL:
http://localhost:8080
4. Start the AI service
Open another terminal:
cd ai-service
Create and activate a virtual environment.

Windows
python -m venv .venv
.venv\Scripts\Activate.ps1
Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
Install dependencies and start FastAPI:
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
AI service URL:
http://localhost:8000
Health endpoint:
http://localhost:8000/health
5. Start the React frontend
Open another terminal:
cd frontend
npm install
npm run dev
Vite typically serves the frontend at:
http://localhost:5173
6. Run with Docker Compose
If Docker Desktop and the required virtualization support are available:
docker compose up --build
Stop the services:
docker compose down

🔌 07. API Reference

The Spring Boot backend exposes REST APIs for the platform's main enterprise modules.
Module	Responsibility
Authentication	Login and authentication
Employees	Employee CRUD and management
Departments	Department management
Attendance	Attendance records and check-in
Visitors	Visitor registration and tracking
Dashboard	Enterprise overview
Analytics	Business metrics
Notifications	Notification workflows
Audit	System activity and audit records


Interactive API documentation
Once the backend is running:
- Swagger UI: http://localhost:8080/swagger-ui/index.html
- OpenAPI JSON: http://localhost:8080/v3/api-docs
Use Swagger UI to inspect the available endpoints, request schemas, and responses exposed by the running backend.

🗄️ 08. Database Design

VisionERP uses PostgreSQL as its primary relational datastore.

Persistence technologies
- Spring Data JPA
- Hibernate
- Flyway migrations
Core domain entities
- User
- Department
- Employee
- Attendance
- Visitor
- Notification
- AuditLog
Schema changes are version-controlled through Flyway migrations, helping keep database evolution organized across development environments.

🔐 09. Security and Engineering

Security and maintainability are considered across the application layers.
Concern	Implementation
Authentication	JWT-based stateless authentication
Authorization	Role-based access control
Password storage	Password hashing
API protection	Protected REST endpoints
Secret handling	Environment-based configuration
Data schema	Flyway migrations
Traceability	Audit logging
Dependency checks	CI security checks


Production hardening considerations
Before production deployment, the system should also be configured with HTTPS/TLS, secure secret management, restricted CORS origins, restricted actuator endpoints, production-grade database credentials, rate limiting, centralized logging, and infrastructure monitoring.

⚠️ 10. Current Limitations

VisionERP is an evolving portfolio project. The following boundaries are documented to distinguish implemented functionality from future extensions:
- The AI assistant currently uses deterministic intent routing rather than a live LLM.
- The computer-vision service currently performs face detection and image analysis; it does not perform biometric identity recognition.
- Some analytics trend values are demonstration values until sufficient historical data is accumulated.
- The attendance workflow currently focuses on check-in; a complete checkout workflow can be extended.
- Production deployment requires additional infrastructure and security hardening.

🗺️ 11. Roadmap

The following improvements are planned extension areas:
- [ ] Integrate an LLM-powered enterprise assistant
- [ ] Expand AI tool and function calling
- [ ] Add richer historical analytics
- [ ] Add attendance checkout workflows
- [ ] Add advanced employee search and filtering
- [ ] Expand notification and event workflows
- [ ] Add comprehensive automated integration tests
- [ ] Improve observability and monitoring
- [ ] Add production deployment configuration
- [ ] Extend computer-vision workflows where appropriate
- [ ] Improve frontend component modularity

💡 12. Engineering Highlights

VisionERP brings several software-engineering concepts together in one application:
```mermaid
mindmap
  root((VisionERP))
    Frontend Engineering
      React
      TypeScript
      Data Visualization
    Backend Engineering
      Spring Boot
      REST APIs
      Business Logic
    Security
      JWT
      RBAC
      Password Hashing
    Data Engineering
      PostgreSQL
      JPA / Hibernate
      Flyway
    AI Integration
      FastAPI
      OpenCV
      Intent Routing
    DevOps
      Docker Compose
      GitHub Actions
      CI Checks
```
The central engineering decision is separation of concerns: enterprise business logic remains in the Java backend, while computer-vision functionality runs as an independent Python service. This allows the two components to evolve without tightly coupling their dependencies.

🤝 13. Contributing

Contributions, suggestions, and improvements are welcome.
1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit and push your branch.
5. Open a Pull Request.
git checkout -b feature/your-feature
git add .
git commit -m "Add your feature"
git push origin feature/your-feature
Please review [CONTRIBUTING.md](CONTRIBUTING.md) for additional guidelines.

📄 14. License

This project is distributed under the MIT License. See LICENSE for the full license text.
<div align="center">Built by Anushka Bharti
B.Tech CSE (AI & ML) · Software Engineering · Java · AI/ML · Backend Development
<a href="https://github.com/AnushkaBharti2">
  <img src="https://img.shields.io/badge/GitHub-AnushkaBharti2-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile"/>
</a>


If you find VisionERP interesting, consider giving the repository a ⭐

<sub>VisionERP — Connecting enterprise workflows through modular software and AI-enabled services.</sub>
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6d28d9,50:1d4ed8,100:07111f&height=110&section=footer" width="100%" alt="Footer banner"/></div>
⭐ If you find this project interesting

Consider starring the repository and exploring the implementation.

VisionERP — Enterprise management with a foundation for AI-powered workflows.

👩‍💻 Built by Anushka Bharti
