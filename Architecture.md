# Architecture & Design Decisions (ADRs) 🏛️

Key architectural decisions are documented as **ADRs (Architecture Decision Records)** inside the repository (`docs/adr/`) and summarized here so every developer understands the context and trade-offs behind our technical stack.

## 1. Architecture Decision Records Index

| ADR | Decision | Status | Sprint |
| :--- | :--- | :--- | :--- |
| **ADR-0001** | **Hybrid Artist Music Providers:** Server-side proxy (`GET /api/artists/:id/music`) combining Ticketmaster links, Spotify API, and MusicBrainz fallback (`docs/adr/0001-artist-music-providers.md`). | ✅ Accepted | Sprint 3 |
| **ADR-0002** | **Decoupled SPA & REST Backend:** React + Vite + TypeScript frontend communicating with a Node.js + Express backend. | ✅ Accepted | Sprint 1 |
| **ADR-0003** | **PostgreSQL & Encrypted OAuth Tokens:** Relational storage for accounts with symmetric encryption (`ENCRYPTION_KEY`) for Spotify tokens at rest. | ✅ Accepted | Sprint 3 |
| **ADR-0004** | **Client-Side Caching (`localStorage`):** Caching Ticketmaster event payloads on the browser to minimize redundant API calls and latency. | ✅ Accepted | Sprint 2 |

---

## 2. Deep Dive: ADR-0001 (Artist Music Providers)
* **Context:** In February 2026, Spotify deprecated the public `top-tracks` endpoint and enforced strict Development Mode limitations (requiring Premium accounts and manual user whitelisting). Relying solely on client-side Spotify calls would break artist pages for unauthenticated users.
* **Decision:** 
  1. Move all music provider calls to the backend (`GET /api/artists/:id/music`) so client secrets never reach the browser.
  2. Resolve the Spotify Artist ID via Ticketmaster `externalLinks` or MusicBrainz relations, enabling the **Open in Spotify** button and **Spotify Embedded Player** without needing Spotify API credentials.
  3. Load official studio discographies from Spotify when server credentials are set, and automatically fall back to **MusicBrainz** otherwise.
* **Consequences:** The artist profile page is resilient; even if Spotify or the backend music service is unreachable, concert listings still render gracefully.