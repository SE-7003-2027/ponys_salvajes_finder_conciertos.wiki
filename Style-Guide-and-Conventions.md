# Style Guide and Conventions

The purpose of this page is to serve as the entry point to know how to write and structure code across the project. All pull requests must comply with these guidelines.

## Naming Conventions
- React Components: Use **PascalCase** for both the component name and its file name (e.g., Footer.tsx, Navbar.tsx).
- React Router Routes (Pages): Use **PascalCase** for both the component name and its file name (e.g., Home.tsx, Login.tsx).
- Variables and Functions: Use **camelCase** for variables, functions, and custom hooks (e.g., fetchEvents, isLoading).
- Constants and Environment Variables: Use **UPPER_SNAKE_CASE** for global configuration values and env variables (e.g., API_SPOTIFY, BLOCK_SIZE).
- Utilities and Services: Use **kebab-case** for non-component files, helpers, and middleware (e.g., format-date.ts, ticketmaster-api.ts).
- Types and Interfaces: Use **PascalCase** (e.g., Concert, UserProfile).

## TypeScript and Typing Rules
- The use of `any` as a type is strictly prohibited.
- Do not use raw strings to represent state or categories. Define, for example, explicit string literal unions:
  ```typescript 
    type EventStatus = 'CONFIRMED' | 'POSTPONED' | 'CANCELLED';
  ```
- Shared entities (e.g., User, Concert, Artist) must live in dedicated files inside `src/types/`. Do not define them inside UI components.

## Project Architecture and Separation of Concerns
- Each file should do one thing (single responsibility).

## Code Quality and Pull Request Standards
- Remove all `console.log` statements before opening a PR.
- Remove all inline TODO comments before opening a PR.
- Follow the Conventional Commits specification:
  - `feat`: New feature.
  - `fix`: Bug fix.
  - `docs`: Documentation updates
  - `refactor`: Code restructuring without behavior changes.
  - `chore`: Dependency updates, tooling, or project configuration.\
  Plus, define a _scope_ whenever possible. The following are examples of well-written commits:
  - `docs(readme): remove unnecessary section about dev dependencies`
  - `feat(api): send an email to the customer when a product is shipped`
  - `fix: prevent race conditions` (without scope)\
  For more information about conventional commits, consult these resources:
  - https://www.conventionalcommits.org/en/v1.0.0/
  - https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13
- Branch names must follow the format `<type>/<short-description>` using **kebab-case**. Use the same prefixes as Conventional Commits to represent intent:
  - `feat/`: New features
  - `fix/`: Bug fixes
  - `refactor/`: Code restructuring without visual or behavioral changes
  - `chore/`: Tooling, build config, or dependency updates
  - `docs/`: Documentation or README updates
  For more information about conventional branch names, consult the following resource:
  - https://conventionalbranch.org/
