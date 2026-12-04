<div align="center">

# Shantanu Kesarwani

### Software Engineer · Full-stack Products · IoT & Connected Systems

I build software across web and mobile interfaces, backend services, and connected-device workflows—from product UI and APIs to telemetry and deployment.

[![GitHub followers](https://img.shields.io/github/followers/Shantanukes?label=Follow&style=flat-square&logo=github)](https://github.com/Shantanukes)
[![Public repositories](https://img.shields.io/badge/Public%20work-Explore-181717?style=flat-square&logo=github)](https://github.com/Shantanukes?tab=repositories)

[Portfolio](https://github.com/Shantanukes?tab=repositories) · [Contact](https://github.com/Shantanukes)

</div>

---

## About

My work spans full-stack web development, connected products, cloud delivery, and applied AI prototypes. I enjoy taking a product from a user-facing workflow through the APIs and data systems behind it, while keeping implementation readable and maintainable.

**Areas of focus**

- **Full-stack engineering:** responsive web applications, REST APIs, and data-backed features
- **IoT and connected systems:** mobile/web experiences, device workflows, and telemetry-oriented dashboards
- **Cloud and delivery:** containerized applications, deployment automation, and CI/CD workflows
- **Product development:** prototypes and domain-focused applications, including agriculture and climate

## Selected projects

| Project | What it demonstrates | Stack |
| --- | --- | --- |
| [TaskFlow — Ethara assignment](https://github.com/Shantanukes/Ethara_assignment) | Kanban-style project and task management with authenticated API routes and role-aware project operations. | React, Vite, Axios · Express, Node.js, MongoDB, Mongoose |
| [Farm Guardian Voice](https://github.com/Shantanukes/farm-guardian-voice) | Agriculture-focused web application built with a typed frontend stack. | React, TypeScript, Vite |
| [ClimaFix](https://github.com/Shantanukes/ClimaFix_) | Responsive website for a climate innovation summit, with interactive navigation and page effects. | HTML, CSS, JavaScript |
| [MEETMUX Python](https://github.com/Shantanukes/MEETMUX_Python) | Python/Jupyter-based project and experimentation. | Python, Jupyter Notebook |

[Browse all public repositories →](https://github.com/Shantanukes?tab=repositories)

## Private work, summarized

Some of my work is in private repositories and is intentionally not linked or identified here. At a high level, it includes **connected-device and telematics experiences**, mobile and web application work, API-backed systems, AI-oriented prototypes, and cloud deployment workflows. Project names, organization details, and implementation specifics are kept private.

## Technology snapshot

Technologies represented across my public projects:

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=fff)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=fff)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=fff)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=fff)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=fff)
![Express](https://img.shields.io/badge/Express-000?style=flat-square&logo=express&logoColor=fff)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=fff)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=fff)

## Architecture spotlight: TaskFlow

The TaskFlow project separates its React client from an Express REST API. The API applies authentication middleware to protected routes and uses Mongoose to persist users, projects, and tasks in MongoDB.

```mermaid
flowchart LR
    U[User] --> UI[React + Vite client]
    UI -->|HTTP / Axios| API[Express REST API]
    API --> AUTH[JWT authentication middleware]
    AUTH --> ROUTES[User, project and task routes]
    ROUTES --> ODM[Mongoose models]
    ODM --> DB[(MongoDB)]
```

The repository README documents the project setup, data model, and API route overview: [Ethara_assignment README](https://github.com/Shantanukes/Ethara_assignment#readme).

## Engineering practices

In TaskFlow, the backend uses Helmet, a configured CORS policy, request-rate limiting, bounded JSON request bodies, JWT-based route protection, and password verification through bcrypt for hashed accounts. The code also retains demo-oriented fallback configuration and legacy plaintext-password support, so production use requires explicit secret configuration and removal of those fallbacks.

## Current learning

- Designing maintainable TypeScript applications and reliable APIs
- Building a stronger foundation in connected-device and telemetry workflows
- Improving cloud deployment and CI/CD practices
- Applying AI capabilities to practical software products

## Collaboration

I’m interested in full-stack product engineering, developer tooling, and projects involving IoT, connected systems, or practical climate and agriculture applications.

**Connect:** [GitHub](https://github.com/Shantanukes)