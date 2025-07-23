# Development Guidelines

This document outlines the coding standards, development practices, and guidelines for contributing to the Effective
Office project.

## Code Style & Conventions

### Kotlin Coding Conventions

The project follows the official [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html) with
the following specifics:

- **Indentation**: 4 spaces (no tabs)
- **Line Length**: Maximum 120 characters
- **Naming Conventions**:
    - Classes: PascalCase (e.g., `RoomBookingService`)
    - Functions/Methods: camelCase (e.g., `bookRoom()`)
    - Variables: camelCase (e.g., `roomId`)
    - Constants: UPPER_SNAKE_CASE (e.g., `MAX_BOOKING_DURATION`)
    - File names: Should match the name of the top-level class (e.g., `RoomBookingService.kt`)
- **Braces**: Opening braces go on the same line as the declaration

### Package Structure

- Packages should be named using the reverse domain name convention: `band.effective.office.<module>.<submodule>`
- Organize packages by feature rather than by layer when possible

### Documentation

- All public APIs should be documented with KDoc comments
- Complex logic should include explanatory comments
- README files should be maintained for each major component

## Development Practices

### Version Control

- **Git Flow**: The project follows a modified Git Flow workflow (see [Git Flow](../docs/GIT_FLOW.md) for details)
- **Commit Messages**: Follow the [Conventional Commits](https://www.conventionalcommits.org/) format
    - Format: `<type>(<scope>): <description>`
    - Example: `feat(booking): add recurring booking functionality`
- **Branches**:
    - `main`: Production-ready code
    - `develop`: Integration branch for features
    - `feature/*`: New features
    - `bugfix/*`: Bug fixes
    - `hotfix/*`: Urgent fixes for production
- **Pull Requests**: All changes should be submitted via pull requests
    - Include a clear description of changes
    - Reference related issues
    - Ensure all tests pass

### Security Practices

- **Secrets Management**: Never commit secrets or credentials to the repository
- **Pre-commit Hook**: Always run the pre-commit hook to scan for potential secrets
- **Input Validation**: Always validate user inputs to prevent injection attacks
- **Authentication**: Properly authenticate and authorize all API requests

### Testing

- **Test Coverage**: Aim for high test coverage, especially for critical components
- **Test Types**:
    - Unit Tests: For individual functions and classes
    - Integration Tests: For component interactions
    - End-to-End Tests: For complete user flows
- **Test Naming**: Use descriptive names that explain what is being tested
    - Format: `should_expectedBehavior_when_stateUnderTest`
    - Example: `should_returnBookingDetails_when_validBookingIdProvided`

### Dependency Management

- **Centralized Versions**: Use the `libs.versions.toml` file for dependency version management
- **Dependency Updates**: Regularly check for and apply dependency updates
- **Minimal Dependencies**: Only add dependencies when necessary

## Build and Deployment

### Gradle

- Use the Kotlin DSL for Gradle build scripts
- Leverage convention plugins from the `build-logic` module
- Follow the multi-module project structure

### Continuous Integration

- All pull requests should pass CI checks before merging
- CI pipeline includes:
    - Building the project
    - Running tests
    - Static code analysis
    - Security scanning

### Deployment

- Follow the deployment instructions in the [Getting Started](./Getting-Started.md) guide
- Use Docker Compose for consistent deployment across environments
- Ensure proper environment variable configuration

## Code Quality

### Code Reviews

- All code should be reviewed by at least one other developer
- Focus on:
    - Correctness
    - Maintainability
    - Performance
    - Security
    - Test coverage

### Static Analysis

- Use static analysis tools to maintain code quality
- Address warnings and issues promptly

### Refactoring

- Regularly refactor code to improve quality and maintainability
- Follow the "Boy Scout Rule": Leave the code better than you found it

## Development Environment

### IDE Setup

- IntelliJ IDEA is the recommended IDE
- Use the EditorConfig plugin for consistent formatting
- Configure the IDE to follow the project's code style

### Local Development

- Use the development Docker Compose configuration for local development
- Leverage hot-reloading when available
- Test changes locally before submitting pull requests

## Troubleshooting

### Common Issues

- If you encounter build issues, try:
    - Cleaning the build: `./gradlew clean`
    - Refreshing Gradle: `./gradlew --refresh-dependencies`
    - Checking for dependency conflicts

### Getting Help

- Check existing documentation
- Ask questions in the project's communication channels
- Create an issue if you encounter a bug

## Additional Resources

- [Kotlin Documentation](https://kotlinlang.org/docs/home.html)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Docker Documentation](https://docs.docker.com/)
- [Git Flow Documentation](../docs/GIT_FLOW.md)