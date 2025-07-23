# Architecture

This document outlines the architecture of the Effective Office project, describing its components, their interactions, and the design principles that guide the system's development.

## System Overview

Effective Office follows a client-server architecture with multiple client applications communicating with a centralized backend. The system is designed to be modular, scalable, and maintainable.

## High-Level Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  Client Apps    │◄───►│  Backend API    │◄───►│  Database       │
│  (Tablet, etc.) │     │  (Spring Boot)  │     │  (PostgreSQL)   │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        ▲                       ▲                       ▲
        │                       │                       │
        ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  External       │     │  Authentication │     │  Backup &       │
│  Services       │     │  & Security     │     │  Recovery       │
│  (Google Cal)   │     │                 │     │                 │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Core Components

### Backend

- **Spring Boot Application**: The core server-side application that handles business logic, data processing, and API endpoints.
- **PostgreSQL Database**: Persistent storage for all application data.
- **RESTful API**: Provides endpoints for client applications to interact with the system.
- **Authentication & Authorization**: Handles user authentication and permission management.

### Clients

- **Tablet Application**: A Kotlin Multiplatform application for meeting room management.
- **iOS Application**: Native iOS application for the tablet interface.
- **Future Clients**: Additional client applications planned for different use cases.

### External Integrations

- **Google Calendar Integration**: Synchronizes bookings with Google Calendar.
- **Other Potential Integrations**: The system is designed to allow for additional integrations as needed.

## Design Principles

### Modularity

The project is structured as a multi-module application, with clear separation of concerns:

- **Backend Modules**: Core, API, Services, Repository, etc.
- **Client Modules**: UI, Domain, Data, etc.
- **Shared Modules**: Common code shared between different parts of the system.

This modular approach allows for:
- Independent development and testing of components
- Easier maintenance and updates
- Better code organization and reusability

### Kotlin-First Approach

The project prioritizes Kotlin as the primary programming language, leveraging its modern features:

- Null safety
- Coroutines for asynchronous programming
- Extension functions
- Data classes
- Functional programming capabilities

### Containerization

The application uses Docker for containerization, providing:

- Consistent development and production environments
- Easy deployment and scaling
- Isolation of services
- Simplified dependency management

## Data Flow

1. **Client Request**: A client application sends a request to the backend API.
2. **Authentication**: The request is authenticated and authorized.
3. **Business Logic**: The backend processes the request according to business rules.
4. **Database Interaction**: Data is retrieved from or stored in the PostgreSQL database.
5. **External Service Integration**: If needed, the backend interacts with external services.
6. **Response**: The backend sends a response back to the client.

## Security Architecture

- **HTTPS**: All communications are encrypted using HTTPS.
- **Authentication**: User authentication is required for accessing protected resources.
- **Authorization**: Role-based access control determines what actions users can perform.
- **Git Hooks**: Pre-commit hooks scan for potential secrets to prevent accidental exposure.
- **Input Validation**: All user inputs are validated to prevent injection attacks.

## Deployment Architecture

The application is deployed using Docker Compose, with separate configurations for development and production environments:

- **Development**: Optimized for developer experience with hot-reloading and debugging capabilities.
- **Production**: Optimized for performance, security, and reliability.

## Architecture Decision Records (ADRs)

Important architectural decisions are documented in the project's documentation:

- [Backend Documentation](../backend/README.md)
- [Client Documentation](../clients/README.md)
- [Build Logic Documentation](../build-logic/README.md)
- [Calendar Integration Documentation](../docs/CALENDAR_INTEGRATION.md)