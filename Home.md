# Welcome to the Ponys Salvajes | Concert Finder Wiki 🎸

## 📖 About the Project and Framework
**Concert Finder** is a full-stack web application developed by the **Ponys Salvajes** team, designed to search, discover, and track live musical events while connecting users' listening habits with upcoming tours.

To manage our engineering lifecycle, we follow the **User Story Mapping (USM)** framework. This methodology allows us to visualize the end-to-end user journey and deliver functional value incrementally through two-week Sprints:
* **Sprint 1:** Core UI architecture, static mock prototypes, and base routing.
* **Sprint 2:** Real-time Ticketmaster Discovery API integration, client-side caching, live search, and local JWT authentication.
* **Sprint 3:** Spotify OAuth 2.0 integration, personalized artist recommendations, encrypted token persistence in PostgreSQL, and hybrid artist music profiles (Spotify + MusicBrainz fallback).

---

## 💻 System Architecture & Stack

We selected a modern, decoupled Single Page Application (SPA) architecture:

| Layer | Technology | Role & Justification |
| :--- | :--- | :--- |
| **Frontend** | **React + Vite + TypeScript** | Component-based UI with strict static typing and fast HMR bundling. |
| **Backend** | **Node.js + Express** | Lightweight RESTful API handling authentication, token encryption, and external API proxying. |
| **Database** | **PostgreSQL** | Relational persistence for user accounts and AES-encrypted Spotify OAuth tokens. |
| **Ticketing API** | **Ticketmaster Discovery API** | Official source for live concert dates, venues, pricing, and direct ticket links. |
| **Music APIs** | **Spotify Web API & MusicBrainz** | Powers user top-artist recommendations, embedded players, and studio discographies. |
| **Testing** | **Node.js Test Runner (`node:test`)** | 28+ automated backend unit tests with mocked `fetch` providers for zero-network CI validation. |

### High-Level System Diagram

```mermaid
flowchart LR
    User((User)) -->|HTTP / 127.0.0.1:5173| Client
    
    subgraph Browser [Frontend SPA - React / Vite / TS]
        Client[UI Components & Pages]
        Cache[(localStorage Cache)]
        Client <--> Cache
    end

    subgraph Server [Backend API - Node.js / Express :3000]
        API[REST Router & Controllers]
        Auth[JWT & AES-256 Crypto]
        MemCache[(In-Memory Music Cache)]
        API --> Auth
        API <--> MemCache
    end

    subgraph Database [Persistence]
        PG[(PostgreSQL\nconcert_finder)]
    end

    subgraph External [External Providers]
        TM[Ticketmaster Discovery API]
        SP[Spotify Web API & OAuth]
        MB[MusicBrainz API]
    end

    Client <-->|REST JSON / JWT| API
    Client <-->|Cached Event Queries| TM
    Auth <-->|SQL Queries| PG
    API <-->|OAuth 2.0 & Discography| SP
    API <-->|Server-side Event Lookup| TM
    API <-->|Fallback Discography| MB
```

---

## 🛠️ Pull Request (PR) Guide
To maintain code quality and prevent regressions, all developers must integrate their changes using the repository's official Pull Request workflow:

1. **Branching:** Create your working branch from the current sprint integration branch (e.g., `feat/sprint-three-music-service-integration`) following `<type>/<short-description>` in `kebab-case`.
2. **Commits:** Commit changes adhering to the **Conventional Commits** specification (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`).
3. **Testing:** Run `cd server && npm test` locally to ensure all unit tests pass before pushing.
4. **Pull Request Template:** When opening a PR on GitHub, `.github/pull_request_template.md` will load automatically. Complete all sections:
   * **Description & Changes Made:** Summarize technical modifications.
   * **Related Issue:** Link the board task using closing keywords (e.g., `Closes #42`).
   * **Type of Change & Checklist:** Mark checkboxes with `[x]`.
5. **Code Review:** Assign at least one reviewer (e.g., `@hervazc` or a team member) and wait for approval before merging.