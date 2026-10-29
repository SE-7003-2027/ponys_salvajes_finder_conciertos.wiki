# Style Guide and Conventions

The purpose of this page is to serve as the entry point to know how to write and structure code across the project. All pull requests must comply with these guidelines.

## Naming Conventions
- React Components: Use **PascalCase** for both the component name and its file name (e.g., Footer.tsx, Navbar.tsx).
- React Router Routes (Pages): Use **PascalCase** for both the component name and its file name (e.g., Home.tsx, Login.tsx).
- Variables and Functions: Use **camelCase** for variables, functions, and custom hooks (e.g., fetchEvents, isLoading).
- Constants and Environment Variables: Use **UPPER_SNAKE_CASE** for global configuration values and env variables (e.g., API_SPOTIFY, BLOCK_SIZE).# Style Guide, Conventions & Quality Standards 📐

To ensure maintainability and clean collaboration across the **Ponys Salvajes** codebase, all contributors adhere to the following standards.

## 1. Naming Conventions

| Element | Convention | Example |
| :--- | :--- | :--- |
| **React Components** | `PascalCase` (Component & Filename) | `ConcertCard.tsx`, `SpotifyPlayer.tsx` |
| **React Pages / Routes** | `PascalCase` | `Home.tsx`, `Login.tsx` |
| **Variables & Functions** | `camelCase` | `getTopArtists()`, `isLoading` |
| **Constants & Env Vars** | `UPPER_SNAKE_CASE` | `VITE_SPOTIFY_CLIENT_ID`, `ENCRYPTION_KEY` |
| **Services & Utilities** | `kebab-case` | `spotify-service.ts`, `recommendation-service.ts` |
| **Types & Interfaces** | `PascalCase` | `SpotifyArtist`, `Concert` |

---

## 2. TypeScript & Architectural Rules
* **Zero `any` Policy:** The use of `any` is strictly prohibited. All API payloads and props must be explicitly typed.
* **Strict Union Types:** Do not use raw strings to represent finite states or categories. Define explicit string literal unions:
  ```typescript
  type EventStatus = 'CONFIRMED' | 'POSTPONED' | 'CANCELLED';
  type ReleaseType = 'album' | 'single';
  ```
* **Centralized Entities:** Shared domain models (`SpotifyArtist`, `Concert`, `User`) must reside inside `client/src/types/` rather than inside UI components.
* **Separation of Concerns (Single Responsibility):** UI components must never call `fetch` directly; all network requests and caching logic belong in `client/src/services/`.

---

## 3. Automated Testing & Pre-PR Quality Checklist
* **Clean Code:** Remove all debugging `console.log` statements and inline `TODO` comments before opening a Pull Request.
* **Backend Unit Tests:** The server includes 28+ automated unit tests built on `node:test` with mocked `fetch` calls (requiring no active database or internet connection). Always verify tests pass before pushing:
  ```bash
  cd server && npm test
  ```
* **Conventional Commits & Branches:**
  * **Branches:** `<type>/<short-description>` in `kebab-case` (e.g., `feat/artist-spotify-profile`, `docs/update-wiki`).
  * **Commits:** `<type>(<scope>): <description>` (e.g., `feat(artist): show Spotify profile, player and discography`, `docs(readme): add PostgreSQL setup`).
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
