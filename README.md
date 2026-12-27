# SprintSense
### Awareness-Centric Collaborative Project Management Platform

SprintSense is a full-stack collaborative project management platform designed to help development teams plan, organize, execute, and monitor their projects through a centralized workspace.

The platform brings together project management, sprint planning, task tracking, real-time communication, and project monitoring. By integrating these workflows into one application, SprintSense aims to improve team coordination, project visibility, and overall execution.

---

## Contributions

SprintSense was developed collaboratively by a team of five members, with responsibilities distributed across infrastructure, backend development, frontend implementation, and application integration.

- **[Sanket Dey](https://github.com/sanket-hasher)** – Contributed to the authentication flow and major backend service foundations, including the Auth Service, dashboard-related backend work, and core platform integration.

- **[Parth](https://github.com/Parth-kn)** – Contributed to the Admin module, including administrative monitoring, user and project management workflows, and related backend development.

- **[Dishika Jain](https://github.com/dishikajain)** – Contributed to the Task Management module, including task-service functionality and task execution workflows.

- **[Isha Sharma](https://github.com/ISharmaCodes)** – Contributed to the Project Management module, including Project Service functionality, project onboarding, workspace operations, member management, and sprint-related workflows.

- **[Subarta Ghosh](https://github.com/subh-ghosh)** – Contributed to the Chat and Collaboration module, frontend integration, repository consolidation, documentation alignment, and final monorepo organization.

### Module Ownership

| Module | Contributor |
|---|---|
| Authentication and Backend Infrastructure | Sanket Dey |
| Administration | Parth |
| Task Management | Dishika Jain |
| Project Management | Isha Sharma |
| Chat and Collaboration | Subarta Ghosh |

The repository represents the consolidated work of the team. Individual contributions reflect the respective development responsibilities within the project.

---

## Problem Statement

Software development teams frequently rely on multiple disconnected tools for project planning, task tracking, communication, and progress monitoring.

This fragmentation can lead to unclear responsibilities, delayed updates, difficulty identifying blockers, and limited visibility into overall project progress.

SprintSense addresses these challenges by providing a centralized collaborative environment where teams can manage projects, organize sprints, assign tasks, communicate, and monitor project activity.

The platform is designed particularly for academic and small development teams that require structured collaboration, transparent task ownership, and better coordination throughout the development lifecycle.

---

## Objectives

- Provide a secure user authentication and account management system.
- Enable project creation, workspace management, and member onboarding.
- Support sprint planning and sprint lifecycle management.
- Facilitate task creation, assignment, and progress tracking.
- Enable real-time communication through sprint-based chatrooms.
- Provide dashboards for project activity and progress monitoring.
- Support administrative oversight of users and projects.
- Demonstrate modular backend development and full-stack application integration.

---

## Core Features

### 1. Authentication and User Management
- User registration and login.
- Password recovery and OTP verification.
- JWT-based authentication.
- User account management.

### 2. Project Management
- Create and manage project workspaces.
- Add and manage project members.
- Assign project-level roles.
- Access project-specific workspaces.

### 3. Sprint Management
- Create planned sprints.
- Activate and manage sprints.
- Organize project activities into time-bound development cycles.
- Track sprint status.

### 4. Task Management
- Create and assign tasks.
- Track task ownership.
- Update task statuses.
- Organize tasks within project sprints.

### 5. Real-Time Collaboration
- Sprint-based chatrooms.
- Real-time message exchange.
- Persistent chat history.
- Team communication within project workspaces.

### 6. Dashboard and Administration
- Project activity monitoring.
- Project health indicators.
- Task and sprint progress summaries.
- Administrative user and project management.
- Analytics and reporting interfaces.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Java, Spring Boot, Node.js, Express.js |
| Database | MongoDB |
| Messaging | Apache Kafka |
| Caching and Presence | Redis |
| Real-Time Communication | Socket.IO |
| Authentication | JWT, HTTP-only Cookies |
| Containerization | Docker, Docker Compose |
| API Communication | REST APIs |

---

## System Architecture

SprintSense follows a modular, service-oriented architecture in which application responsibilities are distributed across dedicated backend modules.

The React frontend provides the user interface, while the backend services handle authentication, project management, task operations, administration, and collaboration.

Supporting infrastructure components facilitate persistent storage, event-driven communication, caching, and real-time interactions.

### High-Level Architecture

```text
                 React Frontend
                       |
                       |
                Node.js Gateway
                       |
          ---------------------------
          |           |             |
        Auth       Project         Task
       Service     Service        Service
          |           |             |
          ---------------------------
                       |
              Supporting Services
                       |
          ---------------------------
          |           |             |
        MongoDB      Kafka         Redis
                       |
                 Real-Time Layer
                       |
                  Socket.IO
                       |
                 Chat / Dashboard
```

*Conceptual representation of the platform. Individual service communication and integration depend on the implemented module.*

---

## Backend Implementation

The consolidated repository contains Node.js and Spring Boot backend components.

The Node.js services cover several application modules, including authentication, project management, task management, administration, chat, and dashboard functionality.

Spring Boot implementations are also included for selected modules.

**Implementation note:** The Spring Boot Project Service and Task Service directories currently contain scaffold implementations intended for future integration with their respective module implementations. They should not be confused with the completed Node.js service implementations.

---

## Infrastructure and Communication

### MongoDB
Used for persistent storage of application data, including users, projects, tasks, and collaboration records.

### Apache Kafka
Supports event-driven communication between application components.

### Redis
Used for caching and real-time presence-related functionality.

### Socket.IO
Enables real-time communication between users through collaborative chat functionality.

### Docker
Provides containerization support for application components and supporting infrastructure.

---

## Documentation

The repository includes project documentation covering:

- Detailed problem statement.
- Project objectives.
- Software requirements.
- User interface and layout design.
- Source code overview.
- Database schema design.
- Execution screenshots.
- Conclusion and future enhancements.

Refer to the documentation directory for the project review report and supporting materials.

---

## Future Enhancements

Potential improvements include:

- Enhanced task dependency visualization.
- Advanced project analytics and reporting.
- Improved notification management.
- Workload distribution and contribution insights.
- Additional collaboration features.
- More comprehensive administrative controls.
- Improved deployment and scalability support.

---

## Conclusion

SprintSense brings project planning, sprint execution, task management, team communication, and project monitoring into a unified collaborative platform.

Through its modular architecture and integration of modern frontend, backend, database, and messaging technologies, the project demonstrates the development of a collaborative full-stack application designed to improve visibility and coordination within software development teams.

---
