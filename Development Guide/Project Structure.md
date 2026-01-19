Project Structure
=================

This document provides a comprehensive overview of the Effective Office codebase organization, including module structure, dependency management, build conventions, and architectural patterns. It serves as a navigation guide for developers to understand how the code is organized and how different components relate to each other.

For information about the overall system architecture and component interactions, see [System Architecture](System Architecture). For details about the build system configuration and tooling, see [Build System & Tooling](Build System And Tooling).

Overall Project Organization
----------------------------

The Effective Office codebase is organized as a multi-module Gradle project with clear separation between backend and client systems. The project follows a feature-based modular architecture where each major functionality is isolated into its own module.

![overall-project-organization.svg](media/project-structure/overall-project-organization.svg)

Backend Module Structure
------------------------

The backend system is organized into three main layers: application, core modules, and feature modules. This structure follows clean architecture principles with clear dependency directions.

![backend-project-strucuture.svg](media/project-structure/backend-project-strucuture.svg)

### Backend Core Modules

| Module | Purpose | Key Responsibilities |
|--------|---------|---------------------|
| `backend:core:domain` | Business Models | Entity definitions, domain logic, business rules |
| `backend:core:data` | Data Transfer | DTOs, API request/response models, serialization |
| `backend:core:repository` | Data Persistence | Database access, JPA repositories, data mapping |

### Backend Feature Modules

| Module                                            | Purpose                 | Key Responsibilities                                           |
|---------------------------------------------------|-------------------------|----------------------------------------------------------------|
| `backend:feature:authorization`                   | Security                | JWT handling, authentication, authorization                    |
| `backend:feature:user`                            | User Management         | User CRUD operations, user profiles                            |
| `backend:feature:workspace`                       | Room Management         | Workspace definitions, room availability                       |
| `backend:feature:booking:core`                    | Booking Logic           | Booking CRUD, validation, business rules                       |
| `backend:feature:booking:calendar:google`         | Google Integration      | Google Calendar API integration                                |
| `backend:feature:booking:calendar:dummy`          | Test Provider           | Mock calendar for testing                                      |
| `backend:feature:calendar-subscription`           | Notifications           | Calendar change subscriptions                                  |
| `backend:feature:notifications`                   | Push Messaging          | Firebase Cloud Messaging integration                           |
| `backend:feature:duolingo`                        | Duolingo Integration    | Duolingo user data retrieval, public API integration           |
| `backend:feature:leader-id`                       | LeaderId Integration    | LeaderId event retrieval, event search, date filtering         |
| `backend:feature:photo-saver:core`                | Photo Synchronization   | Automated photo sync, reaction-based filtering, scheduled sync |
| `backend:feature:photo-saver:provider:mattermost` | Mattermost Provider     | Mattermost API integration, post retrieval, file downloads     |
| `backend:feature:photo-saver:storage:synology`    | Synology Storage        | Synology NAS photo uploads, album management                   |
| `backend:feature:photos:core`                     | Photo Retrieval         | Photo retrieval API, pagination support                        |
| `backend:feature:photos:provider:synology`        | Synology Photo Provider | Synology integration, album filtering                          |
| `backend:feature:sport:core`                      | Sport Tracking          | Sport activity tracking                                        |
| `backend:feature:sport:provider:clockify`         | Clockify Provider       | Clockify API integration                                       |
| `backend:feature:teammates:core`                  | Teammate Management     | Teammate data retrieval, score tracking, active filtering      |
| `backend:feature:teammates:provider:notion`       | Notion Provider         | Notion database integration, teammate data sync                |

Client Applications Structure
-----------------------

The clients/ directory contains three Kotlin Multiplatform applications plus a shared module for common code.

## Tablet Client Module Hierarchy

The tablet client follows a layered architecture with shared core modules and independent feature modules. Each feature module implements complete user workflows while depending on shared infrastructure.

![tablet-module-structure.svg](media/project-structure/tablet-module-structure.svg)

### Tablet Core Modules

| Module | Purpose | Key Responsibilities |
|--------|---------|---------------------|
| `clients:tablet:core:ui` | UI Components | Reusable Compose components, design system |
| `clients:tablet:core:domain` | Business Logic | Use cases, domain models, business rules |
| `clients:tablet:core:data` | Data Access | Repository implementations, network/local data coordination |

### Tablet Feature Modules

| Module | Purpose | Key Responsibilities |
|--------|---------|---------------------|
| `clients:tablet:feature:main` | Home Dashboard | Room status display, navigation hub |
| `clients:tablet:feature:settings` | Configuration | App settings, preferences management |
| `clients:tablet:feature:bookingEditor` | Booking Management | Create, edit, and manage bookings |
| `clients:tablet:feature:fastBooking` | Quick Booking | Rapid room reservation interface |
| `clients:tablet:feature:slot` | Time Visualization | Time slot display and interaction |

## TV Client Module Hierarchy

The TV client follows a layered architecture with shared core modules and independent feature modules. Each feature module implements complete user scenarios using a common infrastructure optimized for TV screens.

![client-module-structure.svg](media/project-structure/tv-module-structure.svg)


### TV Core Modules

| Module | Purpose | Key Responsibilities |
|--------|---------|---------------------|
| `clients:tv:core:ui` | UI Components | Reusable Compose components, theme tokens, focus management for TV navigation |
| `clients:tv:core:domain` | Business Logic | Use cases, domain models, business rules |
| `clients:tv:core:data` | Data Access | Repository implementations, network/local data coordination |

### TV Feature Modules

| Module | Purpose | Key Responsibilities |
|--------|---------|---------------------|
| `clients:tv:feature:menu` | Navigation Hub | Central menu, category selection, autoplay mode configuration |
| `clients:tv:feature:events` | Event Display | Display upcoming events, QR codes for registration |
| `clients:tv:feature:photos` | Photo Carousel | Corporate photo slideshows, carousel browsing |
| `clients:tv:feature:stories` | Story Highlights | Congratulatory messages, community highlights, leaderboards |

## SMS Router Client Module Hierarchy

SMS Router is a lightweight Android application with a flat module structure designed to intercept incoming SMS messages and forward them to configurable webhooks.

![tablet-module-structure.svg](media/project-structure/tablet-module-structure.svg)

### SMS Router Module Structure

| Module | Layer | Purpose | Key Responsibilities |
|--------|-------|---------|---------------------|
| `clients:smsrouter:app` | Main Application | SMS Routing App | Single application module containing all layers |

### SMS Router Feature Modules

| Layer | Purpose | Key Responsibilities |
|------|---------|---------------------|
| `data/` | Data Layer | SmsApiService, repositories, Room database, mappers, dependency injection |
| `domain/` | Domain Layer | Domain models, use cases (e.g. `ForwardSmsUseCase`), interfaces |
| `presentation/` | Presentation Layer | SmsReceiver, MainActivity, Compose screens, ViewModels |

Dependency Management
---------------------

The project uses Gradle Version Catalogs for centralized dependency management. All versions and library definitions are consolidated in a single TOML file, promoting consistency across modules.

![dependency-managment.svg](media/project-structure/dependency-managment.svg)

### Key Version Definitions

| Component | Version | Purpose |
|-----------|---------|---------|
| Kotlin | 2.1.21 | Primary language for both backend and client |
| Spring Boot | 3.5.0 | Backend web framework |
| Compose | 1.8.1 | UI framework for tablet client |
| Ktor | 3.1.3 | HTTP client for API communication |
| PostgreSQL | 42.7.6 | Database driver |
| Decompose | 3.3.0 | Navigation and component lifecycle |

Build System Architecture
-------------------------

The project uses a custom build logic system with convention plugins to standardize module configuration and reduce build script duplication.

![build-system-architecture.svg](media/project-structure/build-system-architecture.svg)

### Convention Plugin Features

The `band.effective.office.client.kmp.feature` plugin automatically configures:

*   Kotlin Multiplatform with common, Android, and iOS targets
*   Compose Multiplatform UI dependencies
*   Core module dependencies (`core:ui`, `core:domain`, `core:data`)
*   Navigation and lifecycle management (Decompose, Essenty)
*   Dependency injection (Koin)
*   Serialization support

Dependency Injection Architecture
---------------------------------

The project uses Koin for dependency injection in the client and Spring's built-in DI for the backend. The client side organizes dependencies into feature-specific modules that can be composed together.

![dependency-injection-architecture.svg](media/project-structure/dependency-injection-architecture.svg)

### Use Case Composition Pattern

The domain module demonstrates a sophisticated use case composition pattern where complex use cases depend on simpler ones:

    // Example: DeleteBookingUseCase dependencies
    DeleteBookingUseCase(
        networkBookingRepository = get(),
        localBookingRepository = get(),
        getRoomByNameUseCase = get(),
    )

This pattern promotes reusability and maintains clear separation of concerns throughout the application.