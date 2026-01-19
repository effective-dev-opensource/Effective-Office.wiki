# Effective Office Wiki

Welcome to the Effective Office documentation wiki. This wiki contains comprehensive information about the Effective Office system, a platform designed to automate various office processes with a primary focus on meeting room booking and workspace management.

## Quick Navigation

### System Overview
- [Overview](Overview) - High-level introduction to the system architecture, core components, and fundamental concepts
- [System Architecture](System-Architecture) - Comprehensive overview of the system architecture, design patterns, and component interactions

### Components
- [Backend System](Backend-System) - Details about the Spring Boot backend application, REST APIs, and core business logic
  - [Booking Management](Booking-Management) - Information about room and workspace reservation functionality
  - [Workspace Management](Workspace-Management) - Information about workspace organization and tracking
  - [Database & Configuration](Database-And-Configuration) - Information about database schema and application configuration
  - [Notifications & Real-time Updates](Notifications-and-Real-time-Updates) - Information about push notifications and real-time synchronization
- [Tablet Client Application](Tablet-Client-Application) - Information about the Compose Multiplatform tablet client application
  - [Navigation and App Structure](Navigation-and-App-Structure) - Information about navigation patterns, component architecture, and application structure
  - [Room Display and Slot Managment](Room-Display-and-Slot-Managment) - Information about room display and time slot management system
  - [Booking Features](Booking-Features) - Information about booking-related features including booking editor, fast booking, and room release
  - [UI Components](Ui-Components) - Information about reusable UI components, date/time pickers, modal dialogs, and design system
- [TV Client Application](TV-Client-Application) - Compose Multiplatform signage client (overview + autoplay)
  - [Autoplay and Story Engine](Autoplay) - Playlist orchestration, story engine, remote control lifecycle
  - [Data Integration Architecture](Data-Integration-Architecture) - HTTP pipelines, repositories, caching, DI
  - [UI Components (TV)](Ui-Components) - Focus-aware design system, remote control inputs, TV-specific theming
- [SMS Router Client Application](SMS-Router-Client-Application) - Android SMS forwarding client
  - [Architecture and Data Flow](Architecture-and-Data-Flow) - Clean architecture layers, SmsReceiver, use cases
  - [Webhook Mapping and Retry Strategy](Webhook-Mapping-and-Retry-Strategy) - Payload mapping, retry policy, logging
  - [UI Components (SMS Router)](SUI-Components) - Compose settings/messages screens, permission handling

### Tablet Features and Implementation
- [Core Features](Core-Features) - Overview of the main features including room booking, real-time status display, and fast booking
  - [Room Booking Workflow](Room-Booking-Workflow) - Information about the end-to-end process for booking meeting rooms
  - [Real-time Availability System](Real-time-Availability-Workflow) - Information about live updates of room availability and booking changes
  - [Fast Booking Feature](Fast-Booking-System) - Information about streamlined interface for immediate room reservations
- [Data & Domain Architecture](Data-and-Domain-Architecture) - Details about the domain layer architecture, use case patterns, and data flow
  - [Domain Use Cases](Domain-Use-Cases) - Information about business logic implementation and use case patterns in the tablet client
  - [Data Layer & Repository](Data-Layer-and-Repository) - Information about data access layer architecture, repository pattern implementations, and data coordination strategies
- [Deployment & Operations](Deployment-and-Operations) - Information about deployment strategies, operational procedures, and production environment setup
  - [Docker Deployment](Docker-Deployment) - Details about containerized deployment architecture using Docker and Docker Compose
  - [Configuration Management](Configuration-Management) - Information about application configuration patterns and environment variable management
  - [Google Workspace & Calendar Integration](Google-Workspace-and-Calendar-Integration) - Comprehensive guide for setting up Google Workspace and Google Calendar with the system

### Development
- [Development Guide](Development-Guide) - Information about project setup, architectural patterns, development workflows, and contribution guidelines
- [Getting Started with Effective Office](Getting-Started-with-Effective-Office) - Comprehensive guide for setting up and running the Effective Office project for local development
- [Project Structure](Project-Structure) - Comprehensive overview of the codebase organization, module structure, and dependency management
- [Build System & Tooling](Build-System-And-Tooling) - Information about Gradle configuration, multiplatform setup, and development tooling
