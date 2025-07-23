# Contributing to Effective Office

Thank you for your interest in contributing to the Effective Office project! This document provides guidelines and instructions for contributing to the project.

## Welcome :raised_hands:

Our project is open-source, and we welcome quality contributions! To make your contribution to the project efficient and easy to check out, please follow the guidelines below.

## Getting Started

### Prerequisites

Before you start contributing, make sure you have:

1. Read the [Project Overview](./Project-Overview.md) to understand the project's goals and vision
2. Set up your development environment following the [Getting Started](./Getting-Started.md) guide
3. Familiarized yourself with the [Development Guidelines](./Development-Guidelines.md)
4. Reviewed the [Git Flow and Commit Rules](../docs/GIT_FLOW.md)

### Finding Issues to Work On

If you want to solve an existing issue in the project:

1. Browse the [Issues](https://github.com/effective-dev-opensource/Effective-Office/issues) tab in the repository
2. Look for issues labeled `good first issue` if you're new to the project
3. Comment on the issue you'd like to work on to let maintainers know you're interested

## Contribution Process

### 1. Fork the Repository

1. Fork the repository to your GitHub account
2. Clone your fork to your local machine:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Effective-Office.git
   cd Effective-Office
   ```
3. Add the original repository as an upstream remote:
   ```bash
   git remote add upstream https://github.com/effective-dev-opensource/Effective-Office.git
   ```

### 2. Create a Branch

Create a new branch for your contribution:

```bash
git checkout -b feature/your-feature-name
```

Use the appropriate prefix for your branch:
- `feature/` for new features
- `bugfix/` for bug fixes
- `docs/` for documentation changes
- `test/` for adding or updating tests
- `refactor/` for code refactoring

### 3. Make Your Changes

1. Make your changes to the codebase
2. Follow the [Development Guidelines](./Development-Guidelines.md)
3. Write or update tests as necessary
4. Ensure your code passes all tests:
   ```bash
   ./gradlew test
   ```
5. Make sure your code follows the project's coding standards

### 4. Commit Your Changes

1. Stage your changes:
   ```bash
   git add .
   ```
2. Commit your changes with a descriptive message following the [Conventional Commits](https://www.conventionalcommits.org/) format:
   ```bash
   git commit -m "feat(component): add new feature"
   ```
3. Push your changes to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

### 5. Submit a Pull Request

1. Go to the [Pull Requests](https://github.com/effective-dev-opensource/Effective-Office/pulls) page of the original repository
2. Click "New Pull Request"
3. Select your fork and branch
4. Fill out the pull request template with:
   - A clear title
   - A detailed description of your changes
   - References to any related issues
   - Any additional information that might be helpful for reviewers
5. Submit the pull request

### 6. Code Review

1. Wait for maintainers to review your pull request
2. Address any feedback or requested changes
3. Once approved, your changes will be merged into the main codebase

## Types of Contributions

### Code Contributions

- Implementing new features
- Fixing bugs
- Improving performance
- Refactoring code

### Documentation Contributions

- Improving or expanding wiki pages
- Adding code comments and documentation
- Creating or updating README files
- Writing tutorials or guides

### Testing Contributions

- Writing unit tests
- Creating integration tests
- Performing manual testing and reporting results

### Design Contributions

- UI/UX improvements
- Visual design assets
- Mockups and prototypes

## Best Practices

### Communication

- Be respectful and considerate in all communications
- Clearly describe your changes and the reasoning behind them
- Ask questions if you're unsure about something
- Respond to feedback in a timely manner

### Code Quality

- Write clean, maintainable code
- Follow the project's coding standards
- Include appropriate tests for your changes
- Document your code as necessary

### Pull Requests

- Keep pull requests focused on a single issue or feature
- Break large changes into smaller, more manageable pull requests
- Update your branch with the latest changes from the main branch before submitting
- Be patient during the review process

## Recognition

Contributors will be recognized in the project in several ways:

- Addition to the AUTHORS file
- Mention in release notes for significant contributions
- Acknowledgment in project documentation

## Questions and Support

If you have questions or need support:

1. Check the existing documentation
2. Look for similar issues in the [Issues](https://github.com/effective-dev-opensource/Effective-Office/issues) tab
3. Reach out to the project maintainers:
   - [Alex Korovyansky](https://t.me/alexkorovyansky) 
   - [Matvey Avgul](https://t.me/matthewavgul) 
   - [Tatyana Terleeva](https://t.me/tatyana_terleeva) 
   - [Stanislav Radchenko](https://github.com/Radch-enko)
   - [Vitaly Smirnov](https://github.com/KrugarValdes)
   - [Victoria Maksimovna](https://t.me/the_koheskine)

Thank you for contributing to Effective Office! Your efforts help make this project better for everyone.