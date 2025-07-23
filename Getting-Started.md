# Getting Started

This guide will help you set up and run the Effective Office project on your local machine for development and testing
purposes.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Git**: For version control and cloning the repository
- **Docker and Docker Compose**: For containerization and running the application
- **JDK 17 or higher**: For Java/Kotlin development
- **Android Studio Meerkat or IntelliJ IDEA 2025+**: For client app development
- **Xcode 16 or newer** (for iOS development): Required for building and running the iOS app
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

## Environment Setup

### 1. Configure Environment Variables

Copy the example environment file and customize it for your setup:

```bash
cp backend/app/src/main/resources/env.example backend/app/src/main/resources/.env
```

Edit the `.env` file with your specific configuration values. This file contains settings for:
- Database connection details
- API ports and URLs
- Authentication settings
- Other service configurations

### 2. Set Up local.properties

The `local.properties` file is used for Android development and API configuration. Create or edit this file in the project root with the following content:

```properties
sdk.dir=/path/to/your/Android/sdk
api.url.release=https://your.production.backend.server
api.url.debug=https://your.development.backend.server
apiKey=YourSecretApiKeyHere
```

Replace `/path/to/your/Android/sdk` with the actual path to your Android SDK installation.

### 3. Configure Firebase for Backend

The backend uses Firebase for notifications. You need to set up Firebase credentials:

**Option 1**: Set the `FIREBASE_SA_JSON` environment variable with the contents of your Firebase service account JSON.

**Option 2**: Place your Firebase service account JSON file at:
```
backend/app/src/main/resources/firebase-credentials.json
```

You can obtain this file from the Firebase Console:
1. Go to Project Settings > Service Accounts
2. Click "Generate New Private Key"
3. Save the downloaded JSON file as `firebase-credentials.json`

### 4. Configure Firebase for Android Client

For the Android client app, you need to set up the Google Services configuration:

1. Obtain the `google-services.json` file from the Firebase Console:
   - Go to Project Settings > Your Apps > Android app
   - Download the `google-services.json` file

2. Place the file at:
   ```
   clients/tablet/composeApp/google-services.json
   ```

## Backend Setup and Launch

This command builds and starts all the necessary containers in detached mode.

### Option 1: Running Locally (Recommended for Development)

1. Create a Docker container with PostgreSQL:
   ```bash
   docker run --name postgres-effectiveoffice -e POSTGRES_DB=effectiveoffice -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:15-alpine
   ```

2. Launch the backend application with the local profile:
   ```bash
   ./gradlew :backend:app:bootRun --args='--spring.profiles.active=local'
   ```
   This will use the configuration from `application-local.yml`.

## Client App Setup and Launch

### Running the Tablet App on Android

1. Open the project in Android Studio or IntelliJ IDEA
2. Sync the Gradle project to download dependencies
3. Select an Android device or emulator
4. Run the `composeApp` configuration

### Running the Tablet App on iOS

1. Install CocoaPods dependencies and generate the Xcode project:
   ```bash
   ./gradlew :clients:tablet:composeApp:podInstall
   ```

2. Open the generated Xcode project:
   ```bash
   open clients/tablet/composeApp/build/xcode-frameworks/ComposeApp.xcodeproj
   ```

3. Select an iOS device or simulator in Xcode
4. Run the project in Xcode

## Verifying the Installation

After starting the application, you can verify that everything is running correctly:

1. Check container status (if using Docker):
   ```bash
   docker-compose ps
   ```

2. View logs (if using Docker):
   ```bash
   docker-compose logs -f
   ```

3. Access the backend API:
   ```
   http://localhost:<port>/api
   ```
   (Replace `<port>` with the actual port configured in your environment)

## Troubleshooting

### Common Issues

1. **Port conflicts**: If you see errors about ports being in use, check if you have other applications using those
   ports and modify the `.env` file accordingly.

2. **Docker issues**: Ensure Docker is running and has sufficient resources allocated.

3. **Build failures**: Check the logs for specific error messages. Most build issues are related to missing dependencies
   or configuration problems.

4. **Firebase configuration issues**: Ensure that your Firebase credentials are correctly set up and that the service
   account has the necessary permissions.

5. **iOS build issues**: Make sure you have the latest version of Xcode and CocoaPods installed.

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
