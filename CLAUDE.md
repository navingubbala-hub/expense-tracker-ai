# CLAUDE.md — Expense Tracker AI

> This file provides guidance for AI assistants (Claude, Copilot, etc.) working in this repository. It describes the project purpose, codebase structure, development workflows, and key conventions.

## Project Overview

**Expense Tracker AI** is an AI-powered expense tracking application. The project aims to help users track, categorize, and analyze their expenses using intelligent automation.

**Repository status:** This project is in its initial bootstrap phase. The codebase is being built from scratch. This document will be updated as the project evolves.

## Repository Structure

```
expense-tracker-ai/
├── CLAUDE.md              # AI assistant guidance (this file)
└── .git/                  # Git configuration
```

> As the project grows, this section should be updated to reflect the actual directory layout, including `src/`, `tests/`, configuration files, and any other top-level directories.

## Tech Stack

_To be determined and updated here once initial project scaffolding is in place._

Likely candidates based on the project name and purpose:
- **Language:** TypeScript / JavaScript or Python
- **Framework:** TBD (e.g., Next.js, Express, FastAPI, Flask)
- **Database:** TBD (e.g., PostgreSQL, SQLite, MongoDB)
- **AI/ML:** TBD (e.g., OpenAI API, Anthropic API, local models)
- **Build tools:** TBD

## Development Workflows

### Getting Started

```bash
# Clone the repository
git clone <repo-url>
cd expense-tracker-ai

# Install dependencies (update once package manager is chosen)
# npm install  OR  pip install -r requirements.txt  OR  pnpm install
```

### Common Commands

_Update this section as scripts and tooling are added._

| Command | Description |
|---------|-------------|
| TBD | Install dependencies |
| TBD | Start development server |
| TBD | Run tests |
| TBD | Run linter |
| TBD | Build for production |

### Git Workflow

- **Main branch:** `main` (or `master` — to be confirmed)
- **Feature branches:** Use descriptive names prefixed by category, e.g., `feature/add-expense-form`, `fix/category-parsing`, `chore/update-deps`
- Write clear, concise commit messages describing the "why" not just the "what"
- Keep commits focused — one logical change per commit
- Push feature branches and open pull requests for review

## Code Conventions

### General Principles

1. **Simplicity first** — Prefer straightforward solutions over clever abstractions
2. **No over-engineering** — Only build what is needed now; avoid speculative features
3. **Consistent naming** — Use the conventions established by the chosen language/framework
4. **Type safety** — Prefer typed languages or type annotations where possible
5. **Security by default** — Never commit secrets, validate user input at boundaries, follow OWASP guidelines

### File & Directory Naming

- Use lowercase with hyphens for file names (e.g., `expense-service.ts`, `parse-receipt.py`)
- Group related files by feature or domain, not by file type
- Keep test files co-located with source files or in a parallel `tests/` directory

### Code Style

- Follow the linter/formatter configuration once established (e.g., ESLint + Prettier, Black + Ruff)
- Avoid adding comments that restate the code; comment only non-obvious logic
- Keep functions small and focused on a single responsibility

### Error Handling

- Handle errors at system boundaries (user input, external APIs, file I/O)
- Use structured error types rather than raw strings where the framework supports it
- Log errors with sufficient context for debugging

## Architecture Guidelines

### Separation of Concerns

- **API/Routes layer** — Handles HTTP requests and responses
- **Service/Business logic layer** — Contains core application logic
- **Data access layer** — Manages database interactions
- **AI/ML layer** — Handles intelligent features (categorization, analysis, etc.)

### Environment & Configuration

- Store secrets and environment-specific config in environment variables (never commit `.env` files)
- Use a `.env.example` file to document required environment variables
- Validate configuration at application startup

### Database

- Use migrations for all schema changes
- Never write raw SQL in route handlers — use the data access layer
- Include appropriate indexes for query performance

## Testing

_Update this section once a testing framework is selected._

- Write tests for business logic and critical paths
- Name test files to mirror source files (e.g., `expense-service.test.ts`)
- Use descriptive test names that explain the expected behavior
- Mock external dependencies (APIs, databases) in unit tests

## AI-Specific Features

Since this is an AI-powered application, follow these additional guidelines:

- **API key management** — Store AI provider API keys in environment variables only
- **Prompt engineering** — Keep prompts in dedicated files or constants, not inline
- **Rate limiting** — Implement rate limiting for AI API calls
- **Fallback behavior** — Always handle AI API failures gracefully with user-friendly messages
- **Cost awareness** — Log token usage and monitor costs; prefer smaller models for simple tasks

## CI/CD

_Update this section once CI/CD pipelines are configured._

Expected pipeline stages:
1. **Lint** — Check code style and formatting
2. **Test** — Run the full test suite
3. **Build** — Compile/bundle the application
4. **Deploy** — Deploy to staging/production

## Important Notes for AI Assistants

1. **Read before writing** — Always read existing files before modifying them
2. **Minimal changes** — Make only the changes necessary to accomplish the task
3. **No secret commits** — Never commit `.env`, API keys, credentials, or tokens
4. **Run tests** — After making changes, run the test suite if one exists
5. **Update this file** — When significant architectural decisions are made or new tooling is added, update this CLAUDE.md to reflect the current state
6. **Check for existing patterns** — Before introducing a new pattern, check if a similar pattern already exists in the codebase and follow it
7. **Preserve working state** — Never leave the codebase in a broken state after making changes

---

_Last updated: 2026-01-30_
_This document should be kept in sync with the actual state of the codebase._
