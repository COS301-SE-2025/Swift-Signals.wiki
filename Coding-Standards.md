# Coding Standards

## Introduction
These coding standards exist to ensure that our codebase is:
- **Consistent**: everyone writes code in the same style.
- **Readable**: anyone can understand and maintain it.
- **Reliable**: fewer bugs through clear patterns.

All team members must follow these guidelines
___

## General Guidelines
- **Indentation**: Use 4 spaces (Python), tabs (Go), 2 spaces (JS/TS).
- **Line Length**: Max 100 characters.
- **Name**:
  - Variables & functions: `snake_case` (Python), `MixedCaps` (Go), `camelCase` (JS/TS).
  - Constants: `ALL_CAPS`.
  - Classes / structs: `PascalCase`.
- **Comments**: Comments should explain *why* and not *what* or *how*. Prefer self-documenting code through the use of explicit variable names; only use comments for complex logic.

> Note: Go uses uppercase and lowercase starting symbols to differentiate between private and public data and thus might not, in those cases, follow these exact naming conventions.
___

## Go Conventions
- Follow [Effective Go](https://go.dev/doc/effective_go).
- **Format** code according to the following (by running `golangci-lint fmt`):
    - `gci`
    - `gofumpt`
    - `goimports`
    - `golines`
- **Lint** code according to the following (by running golangci-lint run):
    - `errcheck`
    - `govet`
    - `ineffassign`
    - `staticcheck`
    - `unused`
    - `loggercheck`
    - `testifylint`
- Use **short variable names** for short-lived variables and receiver variables (`i`, `j`, `ok`) and **descriptive names** otherwise.
- When **handling errors** use the predefined errors from our [custom package](https://github.com/COS301-SE-2025/Swift-Signals/blob/main/shared/error/errors.go).
- **Package names** should be short and lowercase, with no underscores.
- For **logging**, use the `log/slog` package in the standard library.
___

## Python Conventions
- Follow [PEP8](https://peps.python.org/pep-0008/).
- **Format** code with `black`.
- **Lint** code with `flake8`.
- Use `snake_case` for functions and variables.
- For **logging**, use the `logging` module in the standard library.
___

## JavaScript / TypeScript Conventions
- **Format** code with `prettier`.
- **Lint** code with `ESLint`.
- **Variables** follow `camelCase` and **constants** follow `ALL_CAPS`.
- Prefer `const` / `let` over `var`.
- **React components** follow `PascalCase`.
- **Hooks** follow the `useSomething` naming convention.
___

## Git Conventions
- Branch naming:
  - **features**: `feature/<microservice-name>/<feature-name>`
  - **bugfixes**: `fix/<microservice-name>/<fix-name>`
___

## Testing Standards
- All new code must include tests before being merged into the `dev` branch.
- Test names should describe what it is testing:
  - **Do**: `TestUserRegistration_Success`
  - **Don't**: `Test1`
___