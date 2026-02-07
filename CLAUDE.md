# CLAUDE.md — BuyFlix

This file provides context for AI assistants working on the BuyFlix codebase.

## Project Overview

BuyFlix is a media purchase and streaming platform. This repository is in its initial setup phase.

## Repository Status

This project is newly initialized. As the codebase grows, this document should be updated to reflect:
- Technology stack and framework choices
- Directory structure and architecture
- Development workflows and commands
- Testing strategy and conventions
- Code style and patterns

## Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd BuyFlix

# Install dependencies (update once a package manager is chosen)
# npm install / yarn install / pnpm install
```

## Development Workflow

### Branch Naming

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- AI-assisted branches: `claude/<description>-<session-id>`

### Commit Messages

Use clear, descriptive commit messages. Prefer the conventional commits format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `refactor:` for code refactoring
- `test:` for adding or updating tests
- `chore:` for maintenance tasks

### Common Commands

_To be populated as the project takes shape:_

```bash
# Development server
# npm run dev

# Run tests
# npm test

# Lint
# npm run lint

# Build for production
# npm run build
```

## Architecture

_To be documented as the codebase is built out. Should cover:_
- Frontend framework and component structure
- Backend API design and routing
- Database schema and ORM
- Authentication and authorization
- State management approach
- Third-party integrations

## Code Conventions

### General Guidelines

- Keep functions small and focused on a single responsibility
- Prefer explicit over implicit — avoid magic values and unclear abbreviations
- Write self-documenting code; add comments only where intent is non-obvious
- Handle errors at system boundaries (user input, external APIs)
- Avoid premature abstractions — duplication is preferable to the wrong abstraction

### File Organization

_To be defined once the project structure is established._

### Testing

_To be defined once a testing framework is chosen. Should cover:_
- Unit test conventions and file naming
- Integration test approach
- End-to-end test setup
- Minimum coverage expectations

## Environment Variables

_To be documented as environment configuration is added. Example:_

```
# .env.example
# DATABASE_URL=
# API_KEY=
# JWT_SECRET=
```

## Deployment

_To be documented once CI/CD and deployment targets are configured._

## Updating This File

Keep this file current as the project evolves. When making significant changes to:
- Project structure or architecture
- Build system or scripts
- Testing strategy
- Key dependencies
- Development workflows

...update the relevant sections of this document in the same PR.
