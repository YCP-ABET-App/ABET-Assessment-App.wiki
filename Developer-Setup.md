# ABET-App Setup and Development Guide

## Overview

ABET-App is a full-stack application with a Spring Boot backend and Vue.js frontend. The project uses Gradle for build management and includes comprehensive testing with Vitest and Playwright.

## Architecture

- **Backend**: Spring Boot 3.2.0 with REST API, JPA data access, and validation
- **Frontend**: Vue 3 with TypeScript, Vite build system, and Pinia for state management
- **Database**: MariaDB (production) with H2 (development/testing)
- **Testing**: Vitest for unit tests, Playwright for end-to-end tests

## Prerequisites

Before setting up the project, ensure you have the following installed:

- **Java**: JDK 17 or higher (required for Spring Boot 3.2.0)
- **Node.js**: Version 20.19.0+ or 22.12.0+ (as specified in package.json)
- **npm**: Version 9.6.7 or compatible
- **MariaDB**: For production database (optional for development)

## Project Setup

### 1. Clone and Initial Setup

```bash
git clone <repository-url>
cd ABET-App
```

### 2. Backend Setup

The backend uses Gradle with the wrapper, so no additional Gradle installation is required.

```bash
# Make gradlew executable (Linux/macOS)
chmod +x ./gradlew

# Build the project
./gradlew build

# Run tests
./gradlew test
```

### 3. Frontend Setup

The frontend dependencies are automatically managed through Gradle tasks, but you can also work with them directly:

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm ci

# Run development server
npm run dev

# Run unit tests
npm run test:unit

# Build for production
npm run build
```

## Development Workflow

### Running the Application

### Running the Application

#### Development Mode (with H2 Database)
```bash
# Run with development profile
./gradlew bootRun --args='--spring.profiles.active=dev'

# Or set environment variable
export SPRING_PROFILES_ACTIVE=dev
./gradlew bootRun
```

#### Production Mode (with MariaDB)
```bash
# Run with production profile
./gradlew bootRun --args='--spring.profiles.active=prod'
```

#### Default Mode (Full Application)
```bash
# From project root - builds both backend and frontend
./gradlew bootRun
```

#### Backend Only
```bash
# Skip frontend build for faster backend development
./gradlew bootRun -PskipFrontend=true
```

#### Frontend Only (Development)
```bash
cd frontend
npm run dev
```
This runs the frontend development server on `http://localhost:5173` with hot reload.

### Database Configuration

#### Development (H2 Database)
The project includes H2 database for development, which requires no additional setup.

#### Production (MariaDB)
Configure MariaDB connection in your `application.properties`:
```properties
spring.datasource.url=jdbc:mariadb://localhost:3306/abet_app
spring.datasource.username=your_username
spring.datasource.password=your_password
```

## Testing

### Backend Tests
```bash
# Run all backend tests
./gradlew test
```

### Frontend Unit Tests
```bash
# Run frontend unit tests
cd frontend
npm run test:unit

# Or via Gradle
./gradlew testFrontend
```

### End-to-End Tests
```bash
# Run e2e tests
cd frontend
npm run test:e2e
```

The e2e tests use Playwright and are configured to run against:
- **Development**: `http://localhost:5173`
- **CI**: `http://localhost:4173`

## Build Process

### Development Build
```bash
./gradlew build
```

### Production Build
```bash
# Full production build
./gradlew build

# The frontend will be built and copied to src/main/resources/static
# Ready for Spring Boot to serve as a single JAR
```

### Build Optimization

To skip frontend build during backend development:
```bash
./gradlew build -PskipFrontend=true
./gradlew bootRun -PskipFrontend=true
```

## Project Structure

```
ABET-App/
├── src/main/java/           # Spring Boot application code
├── src/main/resources/
│   ├── static/             # Built frontend assets (auto-generated)
│   └── application.properties
├── frontend/
│   ├── src/                # Vue.js application source
│   ├── dist/               # Built frontend (auto-generated)
│   ├── package.json
│   └── vite.config.ts
├── e2e/                    # Playwright end-to-end tests
├── build.gradle            # Gradle build configuration
└── settings.gradle
```

## Development Tools

### Code Quality
- **ESLint**: Configured for Vue, TypeScript, and testing files
- **Prettier**: Code formatting
- **TypeScript**: Type checking for frontend

### Linting and Formatting
```bash
# Lint and fix issues
cd frontend
npm run lint

# Format code
npm run format

# Type check
npm run type-check
```

## Troubleshooting

### Common Issues

**Node.js Version Mismatch**
Ensure you're using Node.js 20.19.0+ or 22.12.0+. Use nvm to manage versions:
```bash
nvm install 20.19.0
nvm use 20.19.0
```

**Frontend Build Failures**
If frontend builds fail, try clearing node_modules:
```bash
cd frontend
rm -rf node_modules package-lock.json
npm ci
```

**Database Connection Issues**
For H2 development database, check the console output for the database URL and credentials.

**Port Conflicts**
- Frontend dev server: `http://localhost:5173`
- Frontend preview: `http://localhost:4173`
- Backend: `http://localhost:8080` (default Spring Boot port)

### JVM Arguments
The project includes specific JVM arguments for testing: `-XX:-UseSharedSpaces`

## Useful Commands

```bash
# Quick development start
./gradlew bootRun

# Full clean build
./gradlew clean build

# Backend only development
./gradlew bootRun -PskipFrontend=true

# Run all tests
./gradlew test

# Frontend development with hot reload
cd frontend && npm run dev
```

## Environment Configuration

The project supports different environments through Spring Boot profiles and can be configured via:
- `application.properties`
- Environment variables
- Command line arguments

For production deployment, ensure MariaDB is configured and accessible before starting the application.