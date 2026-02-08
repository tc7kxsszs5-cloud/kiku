# AGENTS.md

## Project Overview

**kiku** — KIDS: AI-Children's chat protection system.

This project is built using AL (Application Language) for Microsoft Dynamics 365 Business Central.

## Tech Stack

- **Language:** AL (Application Language)
- **Platform:** Microsoft Dynamics 365 Business Central
- **Build Artifacts:** `.app` extension packages

## Project Structure

- Source files use the `.al` extension.
- The `.vscode/` directory contains launch configurations (excluded from version control).
- The `.alpackages/` directory holds symbol references (excluded from version control).
- Translation files (`*.g.xlf`) are auto-generated base translations and should not be manually edited.

## Coding Conventions

- Follow standard AL coding guidelines from Microsoft: https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-al-code-actions
- Use PascalCase for object names, procedure names, and variable names.
- Prefix custom objects with a short, consistent app-specific prefix to avoid naming conflicts.
- Each AL object (table, page, codeunit, etc.) should reside in its own file.
- Keep procedures focused and small; extract reusable logic into codeunits.
- Always add XML documentation comments (`///`) to public procedures.

## Git Workflow

- The `main` branch is the primary branch.
- Use descriptive commit messages that explain the "why" behind changes.
- Keep commits small and focused on a single logical change.

## Build & Deployment

- Use the AL Language extension for VS Code to compile and publish.
- Symbol packages are downloaded into `.alpackages/` and should not be committed.
- The compiled `.app` file is the deployable artifact and is excluded from version control via `.gitignore`.

## Testing

- Write test codeunits using the AL test framework.
- Test codeunit names should follow the pattern `Test_<FeatureArea>`.
- Run tests via the Business Central test runner or the AL Test Tool page.

## Files to Ignore

The following are generated or environment-specific and excluded from source control (see `.gitignore`):

- `.vscode/` — editor/launch configuration
- `.alcache/` — compiler cache
- `.alpackages/` — downloaded symbols
- `.snapshots/` — debugging snapshots
- `.output/` — test output
- `*.app` — compiled extension packages
- `*.g.xlf` — generated translation base files
- `*.flf` — license files
- `rad.json` — rapid application development file
- `TestResults.xml` — test result output
