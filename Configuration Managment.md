Configuration Management
========================

Relevant source files

*   [backend/app/src/main/resources/application.yml](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml)
*   [backend/core/repository/src/main/resources/application-repository.yml](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/core/repository/src/main/resources/application-repository.yml)
*   [backend/core/repository/src/main/resources/db/migration/V1\_\_create\_tables.sql](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/core/repository/src/main/resources/db/migration/V1__create_tables.sql)
*   [backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt)
*   [backend/feature/calendar-subscription/src/main/kotlin/band/effective/office/backend/feature/calendar/subscription/scheduler/CalendarSubscriptionScheduler.kt](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/feature/calendar-subscription/src/main/kotlin/band/effective/office/backend/feature/calendar/subscription/scheduler/CalendarSubscriptionScheduler.kt)
*   [clients/tablet/composeApp/src/androidMain/kotlin/band/effective/office/tablet/ServerMessagingService.kt](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/clients/tablet/composeApp/src/androidMain/kotlin/band/effective/office/tablet/ServerMessagingService.kt)
*   [deploy/dev/Dockerfile](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/dev/Dockerfile)
*   [deploy/prod/Dockerfile](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/Dockerfile)
*   [deploy/prod/docker-compose.yml](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml)

This document covers the configuration architecture of the Effective Office system, including application settings, environment variables, deployment configurations, and configuration best practices. It focuses on how configuration is structured across the Spring Boot backend and deployment environments.

For information about database migrations and schema management, see [Database & Configuration](/effective-dev-opensource/Effective-Office/3.4-database-and-configuration). For deployment procedures and Docker setup, see [Docker Deployment](/effective-dev-opensource/Effective-Office/7.1-docker-deployment).

Configuration Architecture Overview
-----------------------------------

The Effective Office system uses a layered configuration approach with Spring Boot profiles, environment variables, and external credential files. Configuration is separated into application-level settings, feature-specific configurations, and deployment-specific overrides.

#mermaid-hka6sifdnqw{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-hka6sifdnqw .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-hka6sifdnqw .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-hka6sifdnqw .error-icon{fill:#dddddd;}#mermaid-hka6sifdnqw .error-text{fill:#222222;stroke:#222222;}#mermaid-hka6sifdnqw .edge-thickness-normal{stroke-width:1px;}#mermaid-hka6sifdnqw .edge-thickness-thick{stroke-width:3.5px;}#mermaid-hka6sifdnqw .edge-pattern-solid{stroke-dasharray:0;}#mermaid-hka6sifdnqw .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-hka6sifdnqw .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-hka6sifdnqw .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-hka6sifdnqw .marker{fill:#999;stroke:#999;}#mermaid-hka6sifdnqw .marker.cross{stroke:#999;}#mermaid-hka6sifdnqw svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-hka6sifdnqw p{margin:0;}#mermaid-hka6sifdnqw .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-hka6sifdnqw .cluster-label text{fill:#444;}#mermaid-hka6sifdnqw .cluster-label span{color:#444;}#mermaid-hka6sifdnqw .cluster-label span p{background-color:transparent;}#mermaid-hka6sifdnqw .label text,#mermaid-hka6sifdnqw span{fill:#333;color:#333;}#mermaid-hka6sifdnqw .node rect,#mermaid-hka6sifdnqw .node circle,#mermaid-hka6sifdnqw .node ellipse,#mermaid-hka6sifdnqw .node polygon,#mermaid-hka6sifdnqw .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-hka6sifdnqw .rough-node .label text,#mermaid-hka6sifdnqw .node .label text,#mermaid-hka6sifdnqw .image-shape .label,#mermaid-hka6sifdnqw .icon-shape .label{text-anchor:middle;}#mermaid-hka6sifdnqw .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-hka6sifdnqw .rough-node .label,#mermaid-hka6sifdnqw .node .label,#mermaid-hka6sifdnqw .image-shape .label,#mermaid-hka6sifdnqw .icon-shape .label{text-align:center;}#mermaid-hka6sifdnqw .node.clickable{cursor:pointer;}#mermaid-hka6sifdnqw .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-hka6sifdnqw .arrowheadPath{fill:#0b0b0b;}#mermaid-hka6sifdnqw .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-hka6sifdnqw .flowchart-link{stroke:#999;fill:none;}#mermaid-hka6sifdnqw .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-hka6sifdnqw .edgeLabel p{background-color:#ffffff;}#mermaid-hka6sifdnqw .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-hka6sifdnqw .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-hka6sifdnqw .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-hka6sifdnqw .cluster text{fill:#444;}#mermaid-hka6sifdnqw .cluster span{color:#444;}#mermaid-hka6sifdnqw div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-hka6sifdnqw .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-hka6sifdnqw rect.text{fill:none;stroke-width:0;}#mermaid-hka6sifdnqw .icon-shape,#mermaid-hka6sifdnqw .image-shape{background-color:#ffffff;text-align:center;}#mermaid-hka6sifdnqw .icon-shape p,#mermaid-hka6sifdnqw .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-hka6sifdnqw .icon-shape rect,#mermaid-hka6sifdnqw .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-hka6sifdnqw :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}

Application Runtime

Deployment Configuration

Spring Configuration

Configuration Sources

Environment Variables  
(.env files)

Properties Files  
(application.yml)

Credential Files  
(JSON keys)

application.yml  
Main Application Config

application-repository.yml  
Database Profile

GoogleCalendarConfig.kt  
Conditional Bean Config

docker-compose.yml  
Container Environment

Dockerfile  
Runtime Environment

Spring Boot Application  
Configuration Loading

Configuration Beans  
Feature Modules

**Configuration Hierarchy and Loading Process**

Sources: [backend/app/src/main/resources/application.yml](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml) [backend/core/repository/src/main/resources/application-repository.yml](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/core/repository/src/main/resources/application-repository.yml) [backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt) [deploy/prod/docker-compose.yml](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml)

Application Configuration Structure
-----------------------------------

The main application configuration is defined in `application.yml` with modular profile inclusion and environment variable substitution.

### Core Application Settings

Configuration Section

Purpose

Key Settings

Server

HTTP server configuration

Port 8080, context path `/api`

Spring Profiles

Module inclusion

`repository` profile included

JPA/Hibernate

Database ORM settings

DDL auto-update, PostgreSQL dialect

Flyway

Database migrations

Enabled by default, baseline on migrate

Jackson

JSON serialization

Non-null inclusion, case-insensitive enums

SpringDoc

API documentation

Swagger UI, package scanning

Management

Actuator endpoints

Health, info, metrics exposed

Logging

Application logging

Configurable log levels by package

### Environment Variable Configuration

The system extensively uses environment variables for deployment flexibility:

#mermaid-p7enajpaxv{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-p7enajpaxv .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-p7enajpaxv .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-p7enajpaxv .error-icon{fill:#dddddd;}#mermaid-p7enajpaxv .error-text{fill:#222222;stroke:#222222;}#mermaid-p7enajpaxv .edge-thickness-normal{stroke-width:1px;}#mermaid-p7enajpaxv .edge-thickness-thick{stroke-width:3.5px;}#mermaid-p7enajpaxv .edge-pattern-solid{stroke-dasharray:0;}#mermaid-p7enajpaxv .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-p7enajpaxv .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-p7enajpaxv .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-p7enajpaxv .marker{fill:#999;stroke:#999;}#mermaid-p7enajpaxv .marker.cross{stroke:#999;}#mermaid-p7enajpaxv svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-p7enajpaxv p{margin:0;}#mermaid-p7enajpaxv .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-p7enajpaxv .cluster-label text{fill:#444;}#mermaid-p7enajpaxv .cluster-label span{color:#444;}#mermaid-p7enajpaxv .cluster-label span p{background-color:transparent;}#mermaid-p7enajpaxv .label text,#mermaid-p7enajpaxv span{fill:#333;color:#333;}#mermaid-p7enajpaxv .node rect,#mermaid-p7enajpaxv .node circle,#mermaid-p7enajpaxv .node ellipse,#mermaid-p7enajpaxv .node polygon,#mermaid-p7enajpaxv .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-p7enajpaxv .rough-node .label text,#mermaid-p7enajpaxv .node .label text,#mermaid-p7enajpaxv .image-shape .label,#mermaid-p7enajpaxv .icon-shape .label{text-anchor:middle;}#mermaid-p7enajpaxv .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-p7enajpaxv .rough-node .label,#mermaid-p7enajpaxv .node .label,#mermaid-p7enajpaxv .image-shape .label,#mermaid-p7enajpaxv .icon-shape .label{text-align:center;}#mermaid-p7enajpaxv .node.clickable{cursor:pointer;}#mermaid-p7enajpaxv .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-p7enajpaxv .arrowheadPath{fill:#0b0b0b;}#mermaid-p7enajpaxv .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-p7enajpaxv .flowchart-link{stroke:#999;fill:none;}#mermaid-p7enajpaxv .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-p7enajpaxv .edgeLabel p{background-color:#ffffff;}#mermaid-p7enajpaxv .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-p7enajpaxv .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-p7enajpaxv .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-p7enajpaxv .cluster text{fill:#444;}#mermaid-p7enajpaxv .cluster span{color:#444;}#mermaid-p7enajpaxv div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-p7enajpaxv .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-p7enajpaxv rect.text{fill:none;stroke-width:0;}#mermaid-p7enajpaxv .icon-shape,#mermaid-p7enajpaxv .image-shape{background-color:#ffffff;text-align:center;}#mermaid-p7enajpaxv .icon-shape p,#mermaid-p7enajpaxv .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-p7enajpaxv .icon-shape rect,#mermaid-p7enajpaxv .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-p7enajpaxv :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}

Application Configuration

Deployment Environment

SPRING\_DATASOURCE\_URL  
SPRING\_DATASOURCE\_USERNAME  
SPRING\_DATASOURCE\_PASSWORD

DEFAULT\_CALENDAR  
CALENDAR\_APPLICATION\_NAME  
CALENDAR\_DELEGATED\_USER

GOOGLE\_CREDENTIALS\_FILE  
FIREBASE\_CREDENTIALS

APPLICATION\_URL  
LOG\_LEVEL  
MIGRATIONS\_ENABLE

Database Connection  
HikariCP Pool

Calendar Provider  
Google API Client

Push Notifications  
Firebase Integration

Server Settings  
Logging Levels

**Environment Variable Mapping to Application Features**

Sources: [backend/app/src/main/resources/application.yml74-91](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml#L74-L91) [backend/core/repository/src/main/resources/application-repository.yml3-5](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/core/repository/src/main/resources/application-repository.yml#L3-L5) [deploy/prod/docker-compose.yml16-18](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml#L16-L18)

Database Configuration
----------------------

Database configuration is handled through the `repository` profile with connection pooling and migration management.

### Connection Pool Settings

The system uses HikariCP for database connection pooling with optimized settings:

*   **Connection Timeout**: 30 seconds
*   **Maximum Pool Size**: 10 connections
*   **Minimum Idle**: 5 connections
*   **Pool Name**: `EffectiveOfficeHikariCP`

### Migration Configuration

Flyway handles database schema migrations with the following settings:

*   **Enabled**: Controlled by `MIGRATIONS_ENABLE` environment variable (default: true)
*   **Baseline on Migrate**: true for existing databases
*   **Locations**: `classpath:db/migration`
*   **Table**: `flyway_schema_history`

Sources: [backend/core/repository/src/main/resources/application-repository.yml7-11](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/core/repository/src/main/resources/application-repository.yml#L7-L11) [backend/app/src/main/resources/application.yml20-24](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml#L20-L24)

Calendar Integration Configuration
----------------------------------

Google Calendar integration uses conditional configuration based on the `calendar.provider` property.

### Calendar Provider Settings

Property

Purpose

Default/Example

`calendar.provider`

Provider type

`google` or `dummy`

`calendar.default-calendar`

Default calendar ID

From `DEFAULT_CALENDAR` env var

`calendar.application-name`

Google API app name

From `CALENDAR_APPLICATION_NAME`

`calendar.delegated-user`

Impersonation email

From `CALENDAR_DELEGATED_USER`

`calendar.credentials.file`

OAuth2 credentials

`classpath:google-credentials.json`

### Google Calendar Bean Configuration

The `GoogleCalendarConfig` class provides conditional bean creation:

#mermaid-sfruvti51c{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-sfruvti51c .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-sfruvti51c .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-sfruvti51c .error-icon{fill:#dddddd;}#mermaid-sfruvti51c .error-text{fill:#222222;stroke:#222222;}#mermaid-sfruvti51c .edge-thickness-normal{stroke-width:1px;}#mermaid-sfruvti51c .edge-thickness-thick{stroke-width:3.5px;}#mermaid-sfruvti51c .edge-pattern-solid{stroke-dasharray:0;}#mermaid-sfruvti51c .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-sfruvti51c .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-sfruvti51c .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-sfruvti51c .marker{fill:#999;stroke:#999;}#mermaid-sfruvti51c .marker.cross{stroke:#999;}#mermaid-sfruvti51c svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-sfruvti51c p{margin:0;}#mermaid-sfruvti51c .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-sfruvti51c .cluster-label text{fill:#444;}#mermaid-sfruvti51c .cluster-label span{color:#444;}#mermaid-sfruvti51c .cluster-label span p{background-color:transparent;}#mermaid-sfruvti51c .label text,#mermaid-sfruvti51c span{fill:#333;color:#333;}#mermaid-sfruvti51c .node rect,#mermaid-sfruvti51c .node circle,#mermaid-sfruvti51c .node ellipse,#mermaid-sfruvti51c .node polygon,#mermaid-sfruvti51c .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-sfruvti51c .rough-node .label text,#mermaid-sfruvti51c .node .label text,#mermaid-sfruvti51c .image-shape .label,#mermaid-sfruvti51c .icon-shape .label{text-anchor:middle;}#mermaid-sfruvti51c .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-sfruvti51c .rough-node .label,#mermaid-sfruvti51c .node .label,#mermaid-sfruvti51c .image-shape .label,#mermaid-sfruvti51c .icon-shape .label{text-align:center;}#mermaid-sfruvti51c .node.clickable{cursor:pointer;}#mermaid-sfruvti51c .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-sfruvti51c .arrowheadPath{fill:#0b0b0b;}#mermaid-sfruvti51c .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-sfruvti51c .flowchart-link{stroke:#999;fill:none;}#mermaid-sfruvti51c .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-sfruvti51c .edgeLabel p{background-color:#ffffff;}#mermaid-sfruvti51c .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-sfruvti51c .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-sfruvti51c .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-sfruvti51c .cluster text{fill:#444;}#mermaid-sfruvti51c .cluster span{color:#444;}#mermaid-sfruvti51c div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-sfruvti51c .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-sfruvti51c rect.text{fill:none;stroke-width:0;}#mermaid-sfruvti51c .icon-shape,#mermaid-sfruvti51c .image-shape{background-color:#ffffff;text-align:center;}#mermaid-sfruvti51c .icon-shape p,#mermaid-sfruvti51c .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-sfruvti51c .icon-shape rect,#mermaid-sfruvti51c .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-sfruvti51c :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}

External Dependencies

Bean Creation Process

Configuration Conditions

@ConditionalOnProperty  
calendar.provider = 'google'

httpTransport()  
GoogleNetHttpTransport

googleCredentials()  
OAuth2 + Delegation

calendar()  
Google Calendar API Client

google-credentials.json  
Service Account Key

Google Calendar API  
CalendarScopes.CALENDAR

**Google Calendar Configuration Bean Lifecycle**

Sources: [backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt22-64](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt#L22-L64) [backend/app/src/main/resources/application.yml76-82](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml#L76-L82)

Notification Configuration
--------------------------

Calendar subscription and push notification configuration supports both production and test environments.

### Calendar Subscription Settings

Property

Purpose

`calendar.subscription.default-app-email`

Default application email

`calendar.subscription.application-url`

Production webhook URL

`calendar.subscription.test-application-url`

Test environment webhook URL

`calendar.subscription.calendars`

Production calendar list

`calendar.subscription.test-calendars`

Test calendar list

`calendar.subscription.firebase-credentials`

Firebase service account key

The `CalendarSubscriptionScheduler` uses these settings to maintain Google Calendar push notification channels with automatic renewal every 6 days.

Sources: [backend/app/src/main/resources/application.yml84-91](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml#L84-L91) [backend/feature/calendar-subscription/src/main/kotlin/band/effective/office/backend/feature/calendar/subscription/scheduler/CalendarSubscriptionScheduler.kt27-48](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/feature/calendar-subscription/src/main/kotlin/band/effective/office/backend/feature/calendar/subscription/scheduler/CalendarSubscriptionScheduler.kt#L27-L48)

Deployment Configuration
------------------------

Docker Compose orchestrates the complete application stack with environment-based configuration.

### Service Configuration

#mermaid-35marn342ac{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-35marn342ac .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-35marn342ac .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-35marn342ac .error-icon{fill:#dddddd;}#mermaid-35marn342ac .error-text{fill:#222222;stroke:#222222;}#mermaid-35marn342ac .edge-thickness-normal{stroke-width:1px;}#mermaid-35marn342ac .edge-thickness-thick{stroke-width:3.5px;}#mermaid-35marn342ac .edge-pattern-solid{stroke-dasharray:0;}#mermaid-35marn342ac .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-35marn342ac .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-35marn342ac .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-35marn342ac .marker{fill:#999;stroke:#999;}#mermaid-35marn342ac .marker.cross{stroke:#999;}#mermaid-35marn342ac svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-35marn342ac p{margin:0;}#mermaid-35marn342ac .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-35marn342ac .cluster-label text{fill:#444;}#mermaid-35marn342ac .cluster-label span{color:#444;}#mermaid-35marn342ac .cluster-label span p{background-color:transparent;}#mermaid-35marn342ac .label text,#mermaid-35marn342ac span{fill:#333;color:#333;}#mermaid-35marn342ac .node rect,#mermaid-35marn342ac .node circle,#mermaid-35marn342ac .node ellipse,#mermaid-35marn342ac .node polygon,#mermaid-35marn342ac .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-35marn342ac .rough-node .label text,#mermaid-35marn342ac .node .label text,#mermaid-35marn342ac .image-shape .label,#mermaid-35marn342ac .icon-shape .label{text-anchor:middle;}#mermaid-35marn342ac .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-35marn342ac .rough-node .label,#mermaid-35marn342ac .node .label,#mermaid-35marn342ac .image-shape .label,#mermaid-35marn342ac .icon-shape .label{text-align:center;}#mermaid-35marn342ac .node.clickable{cursor:pointer;}#mermaid-35marn342ac .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-35marn342ac .arrowheadPath{fill:#0b0b0b;}#mermaid-35marn342ac .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-35marn342ac .flowchart-link{stroke:#999;fill:none;}#mermaid-35marn342ac .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-35marn342ac .edgeLabel p{background-color:#ffffff;}#mermaid-35marn342ac .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-35marn342ac .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-35marn342ac .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-35marn342ac .cluster text{fill:#444;}#mermaid-35marn342ac .cluster span{color:#444;}#mermaid-35marn342ac div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-35marn342ac .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-35marn342ac rect.text{fill:none;stroke-width:0;}#mermaid-35marn342ac .icon-shape,#mermaid-35marn342ac .image-shape{background-color:#ffffff;text-align:center;}#mermaid-35marn342ac .icon-shape p,#mermaid-35marn342ac .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-35marn342ac .icon-shape rect,#mermaid-35marn342ac .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-35marn342ac :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}

Runtime Environment

Configuration Mapping

Docker Services

Environment Files

.env  
Environment Variables

app service  
Spring Boot Application

db service  
PostgreSQL 15

caddy service  
Reverse Proxy

SPRING\_DATASOURCE\_URL  
POSTGRES\_USER  
POSTGRES\_PASSWORD

POSTGRES\_DB  
POSTGRES\_USER  
POSTGRES\_PASSWORD

LABEL  
CADDY\_INGRESS\_NETWORK

effective-office-network  
caddy network

postgres-data  
caddy\_data  
caddy\_config

**Docker Compose Service Configuration and Dependencies**

### Key Deployment Settings

*   **Application Port**: 8080 (exposed internally)
*   **Database Port**: 5432 (exposed externally for development)
*   **Reverse Proxy**: Caddy with automatic SSL
*   **Health Checks**: PostgreSQL readiness checks
*   **Restart Policy**: `unless-stopped` for all services
*   **Networks**: Isolated bridge network with external Caddy network

Sources: [deploy/prod/docker-compose.yml6-28](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml#L6-L28) [deploy/prod/docker-compose.yml30-48](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml#L30-L48) [deploy/prod/docker-compose.yml50-64](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml#L50-L64)

Configuration Best Practices
----------------------------

### Security Considerations

1.  **Credential Management**: Service account keys stored as external files, referenced via environment variables
2.  **Environment Separation**: Separate configuration for production and test environments
3.  **Database Security**: Connection credentials passed through environment variables, not hardcoded
4.  **API Keys**: JWT-based authentication with API key management through database

### Operational Guidelines

1.  **Environment Variables**: All deployment-specific values externalized to `.env` files
2.  **Profile Usage**: Spring profiles separate concerns (repository, calendar provider)
3.  **Conditional Configuration**: Feature-specific beans loaded only when needed
4.  **Health Monitoring**: Actuator endpoints exposed for monitoring and health checks
5.  **Logging Strategy**: Configurable log levels with package-specific granularity

### Configuration Validation

The system includes several validation mechanisms:

*   **Database Health Checks**: PostgreSQL readiness validation in Docker Compose
*   **Calendar Provider Validation**: Conditional bean loading prevents misconfiguration
*   **Migration Safety**: Flyway baseline-on-migrate prevents data loss
*   **Connection Pool Monitoring**: HikariCP provides connection pool metrics

Sources: [backend/app/src/main/resources/application.yml46-53](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/app/src/main/resources/application.yml#L46-L53) [deploy/prod/docker-compose.yml44-48](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/deploy/prod/docker-compose.yml#L44-L48) [backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt22](https://github.com/effective-dev-opensource/Effective-Office/blob/b857ec7b/backend/feature/booking/calendar/google/src/main/kotlin/band/effective/office/backend/feature/booking/calendar/google/GoogleCalendarConfig.kt#L22-L22)