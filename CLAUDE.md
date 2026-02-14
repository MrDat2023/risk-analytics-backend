# CLAUDE.md — Risk Analytics Backend

This file provides guidance for AI assistants (and developers) working on the **risk-analytics-backend** project.

## Project Overview

**risk-analytics-backend** is a backend service for risk analytics. The repository is currently in its initial setup phase with no source code committed yet.

**Repository:** `MrDat2023/risk-analytics-backend`

## Repository Status

This is a **new, empty repository**. No source code, configuration files, dependencies, or CI/CD pipelines have been set up yet. The sections below serve as a guide for establishing conventions as the project is built out.

---

## Development Guidelines

### Branch Strategy

- **Main branch:** `main` (to be created with the first commit)
- **Feature branches:** Use the pattern `claude/<description>-<id>` or `feature/<description>`
- Always create pull requests for merging into `main`
- Never force-push to `main`

### Commit Messages

- Use clear, descriptive commit messages
- Follow conventional commit format when possible: `type(scope): description`
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`
- Keep the subject line under 72 characters
- Use the body for additional context when needed

### Code Style

When source code is added, follow these conventions:

- Use a linter and formatter (e.g., ESLint + Prettier for TypeScript/JavaScript, or the equivalent for the chosen language)
- Maintain consistent naming conventions across the codebase
- Write self-documenting code; add comments only where logic is non-obvious
- Avoid over-engineering — keep solutions simple and focused on current requirements

### Testing

- Write tests for all new functionality
- Maintain test files alongside source code or in a dedicated `tests/` directory
- Run the full test suite before pushing changes
- Aim for meaningful test coverage rather than chasing metrics

### Security

- Never commit secrets, API keys, or credentials
- Use environment variables for configuration (document them in `.env.example`)
- Validate all external input at system boundaries
- Follow OWASP best practices for backend services

---

## Project Setup (To Be Configured)

The following items need to be established as the project is built out:

- [ ] Choose language/framework (e.g., Node.js/Express, Python/FastAPI, Go, Java/Spring)
- [ ] Initialize package manager and dependency management
- [ ] Set up project directory structure
- [ ] Configure linting and formatting tools
- [ ] Set up testing framework
- [ ] Configure CI/CD pipeline
- [ ] Set up database and migrations
- [ ] Add Docker configuration for local development
- [ ] Create `.env.example` with required environment variables
- [ ] Set up API documentation (e.g., OpenAPI/Swagger)

---

## Common Commands

_To be updated once the project tooling is established._

```bash
# Example placeholders — replace with actual commands
# Install dependencies
# npm install / pip install -r requirements.txt / go mod download

# Run development server
# npm run dev / python main.py / go run cmd/server/main.go

# Run tests
# npm test / pytest / go test ./...

# Run linter
# npm run lint / flake8 / golangci-lint run

# Build for production
# npm run build / docker build .
```

---

## Architecture (To Be Defined)

Typical structure for a risk analytics backend:

```
risk-analytics-backend/
├── CLAUDE.md              # This file
├── README.md              # Project readme
├── src/                   # Application source code
│   ├── api/               # API routes/controllers
│   ├── services/          # Business logic
│   ├── models/            # Data models / schemas
│   ├── middleware/         # Request middleware
│   ├── config/            # Configuration management
│   └── utils/             # Shared utilities
├── tests/                 # Test files
├── migrations/            # Database migrations
├── docs/                  # Documentation
├── docker-compose.yml     # Local development setup
├── Dockerfile             # Container image
└── .env.example           # Environment variable template
```

---

## Notes for AI Assistants

- **Read before editing:** Always read existing files before making modifications.
- **Minimal changes:** Only make changes that are directly requested. Avoid unnecessary refactoring.
- **No guessing:** If a file or dependency doesn't exist yet, do not assume its contents. Ask or check first.
- **Security first:** Never introduce hardcoded secrets or insecure patterns.
- **Test your changes:** Run tests after making changes when a test suite is available.
- **Update this file:** When significant project structure or workflow changes are made, update this CLAUDE.md to reflect the current state.
