# Components

This document provides detailed information about the various components that make up the Effective Office project.

## Project Structure Overview

The Effective Office project follows a modular structure:

```
effective-office/
├── backend/           # Server-side application
│   └── README.md      # Detailed backend documentation
├── clients/           # Client applications
│   └── README.md      # Detailed client documentation
├── iosApp/            # iOS tablet application
├── deploy/            # Deployment configurations
│   ├── dev/           # Development environment
│   └── prod/          # Production environment
├── scripts/           # Utility scripts
│   ├── git-hooks/     # Git hooks for development
│   └── install.sh     # Installation script
└── build-logic/       # Build configuration
```

## Backend Components

The backend is a Spring Boot application that provides the core functionality of the system.

### Core Modules

- **API**: Defines the REST endpoints and controllers
- **Services**: Contains business logic and service implementations
- **Repository**: Data access layer for interacting with the database
- **Domain**: Entity definitions and domain models
- **Config**: Configuration classes for the application
- **Security**: Authentication and authorization components

### Database

The backend uses PostgreSQL as its primary database. Key aspects include:

- **Entity Relationships**: Well-defined relationships between domain entities
- **Migrations**: Database schema evolution management
- **Optimized Queries**: Efficient data access patterns

### External Integrations

- **Google Calendar**: Integration for synchronizing meeting room bookings
- **Authentication Providers**: Support for various authentication methods

## Client Components

### Tablet Application

The tablet application is a Kotlin Multiplatform application designed for meeting room management.

#### Key Features

- **Real-time Availability Display**: Shows up-to-date status of meeting rooms
- **Booking Interface**: Allows users to book rooms for specific time slots
- **Room Management**: Provides tools for managing room resources

#### Technical Components

- **UI Layer**: Compose Multiplatform for cross-platform UI
- **Domain Layer**: Business logic and use cases
- **Data Layer**: Data access and repository implementations
- **Navigation**: Screen navigation and routing

### iOS Application

A native iOS application that shares code with the Kotlin Multiplatform tablet application.

### SMS Router

A client application for handling SMS communications.

## Deployment Components

### Development Environment

- **Docker Compose Configuration**: Defines services for local development
- **Environment Variables**: Configuration for the development environment
- **Hot Reloading**: Support for rapid development cycles

### Production Environment

- **Docker Compose Configuration**: Optimized for production use
- **Environment Variables**: Secure configuration for production
- **Backup Solutions**: Data backup and recovery mechanisms

## Build System

The project uses Gradle with Kotlin DSL for build configuration.

### Build Logic

- **Convention Plugins**: Shared build logic across modules
- **Dependency Management**: Centralized version control for dependencies
- **Build Tasks**: Custom tasks for project-specific operations

## Utility Scripts

### Git Hooks

- **Pre-commit Hook**: Scans for potential secrets using Gitleaks
- **Other Hooks**: Additional checks for code quality and formatting

### Installation Script

- **Environment Setup**: Configures the development environment
- **Git Hook Installation**: Sets up necessary git hooks

## Media Resources

The project includes various media resources:

- **Images**: UI assets and graphics
- **Animations**: UI animations and transitions
- **Demo Materials**: Demonstration materials for presentations

## Documentation

- **README Files**: Each major component has its own README with specific documentation
- **API Documentation**: Documentation for the REST API endpoints
- **Wiki**: This wiki provides comprehensive project documentation

## Component Interactions

### Backend-Client Communication

- **REST API**: Primary method of communication between clients and backend
- **Data Transfer Objects (DTOs)**: Structured data exchange format
- **Error Handling**: Standardized error responses and handling

### Database Interactions

- **Repository Pattern**: Abstracts database access
- **Connection Pooling**: Efficient database connection management
- **Transaction Management**: Ensures data consistency

## Component Dependencies

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│             │     │             │     │             │
│  Clients    │────►│  Backend    │────►│  Database   │
│             │     │             │     │             │
└─────────────┘     └─────────────┘     └─────────────┘
                          │
                          ▼
                    ┌─────────────┐
                    │             │
                    │  External   │
                    │  Services   │
                    │             │
                    └─────────────┘
```

## Future Components

The project roadmap includes plans for additional components:

- **TV Application**: For displaying corporate news and information
- **Analytics Dashboard**: For visualizing office usage statistics
- **Mobile Applications**: For employee access on personal devices

## Component Documentation

For more detailed information about specific components, refer to:

- [Backend Documentation](../backend/README.md)
- [Client Documentation](../clients/README.md)
- [Build Logic Documentation](../build-logic/README.md)
- [Calendar Integration Documentation](../docs/CALENDAR_INTEGRATION.md)