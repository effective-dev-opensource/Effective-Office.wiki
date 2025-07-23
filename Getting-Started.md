# Getting Started

This guide will help you set up and run the Effective Office project on your local machine for development and testing
purposes.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Git**: For version control and cloning the repository
- **Docker and Docker Compose**: For containerization and running the application
- **JDK 17 or higher**: For Java/Kotlin development
- **Gitleaks**: For development security (prevents accidental secret leaks)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/effective-dev-opensource/Effective-Office.git
cd Effective-Office
```

### 2. Set Up Git Hooks

Run the installation script to set up git hooks:

```bash
./scripts/install.sh
```

This script installs a pre-commit hook that scans for potential secrets using Gitleaks, helping prevent accidental
exposure of sensitive information.

### 3. Configure Environment Variables

Copy the example environment file and customize it for your setup:

```bash
cp deploy/dev/.env.example deploy/dev/.env
```

Edit the `.env` file with your specific configuration values.

### 4. Build and Run the Application

Navigate to the development deployment directory and start the application:

```bash
cd deploy/dev
docker-compose up -d
```

This command builds and starts all the necessary containers in detached mode.

## Verifying the Installation

After starting the application, you can verify that everything is running correctly:

1. Check container status:
   ```bash
   docker-compose ps
   ```

2. View logs:
   ```bash
   docker-compose logs -f
   ```

3. Access the backend API (if available):
   ```
   http://localhost:<port>/api
   ```
   (Replace `<port>` with the actual port configured in your environment)

## Development Workflow

### Building the Project

To build the project without running it:

```bash
./gradlew build
```

### Running Tests

To run the tests:

```bash
./gradlew test
```

### Stopping the Application

To stop the running containers:

```bash
cd deploy/dev
docker-compose down
```

Add `-v` flag to remove volumes as well:

```bash
docker-compose down -v
```

## Troubleshooting

### Common Issues

1. **Port conflicts**: If you see errors about ports being in use, check if you have other applications using those
   ports and modify the `.env` file accordingly.

2. **Docker issues**: Ensure Docker is running and has sufficient resources allocated.

3. **Build failures**: Check the logs for specific error messages. Most build issues are related to missing dependencies
   or configuration problems.

### Getting Help

If you encounter any issues not covered here, please:

1. Check the existing [GitHub issues](https://github.com/effective-dev-opensource/Effective-Office/issues)
2. Create a new issue if your problem hasn't been reported
3. Reach out to the project maintainers listed in the README

## Next Steps

Once you have the project up and running, you might want to:

- Explore the [Architecture](./Architecture.md) to understand how the system is designed
- Check out the [Components](./Components.md) to learn about different parts of the system
- Read the [Development Guidelines](./Development-Guidelines.md) to understand coding standards
- Look at [Contributing](./Contributing.md) if you want to contribute to the project