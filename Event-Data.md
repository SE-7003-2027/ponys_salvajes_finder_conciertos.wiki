# Event Data, Music Providers & Caching 🎶

Concert Finder aggregates live event data and rich artist discographies by combining client-side caching with a fault-tolerant backend provider pipeline.

## 1. Live Concert Data (Ticketmaster Discovery API)
The application transitioned from static mocks (`concerts.mock.ts`) to live data sourced from the **Ticketmaster Discovery API**.
* **Client-Side Caching (`client/src/services/cache.ts`):** To prevent hitting Ticketmaster rate limits and optimize page load times, event responses are cached in `localStorage` with TTL (Time-To-Live) validation.
* **Normalized Entities:** Raw Ticketmaster payloads are mapped into strict TypeScript interfaces (`src/types/`) containing venue coordinates, dates, price ranges, and direct ticketing URLs.

---

## 2. Hybrid Artist Music Pipeline (Sprint 3)
When a user visits an artist profile (`/artist/:id`), the backend endpoint `GET /api/artists/:id/music` resolves the artist's music catalog without exposing any API secrets to the browser.

### Architectural Highlights (`ADR-0001`)
Because Spotify removed the public `top-tracks` endpoint in February 2026 and restricts Development Mode apps, we engineered a **multi-provider fallback system**:
1. **Spotify ID Resolution:** Extracted directly from Ticketmaster's `externalLinks` payload or resolved via **MusicBrainz** URL relations.
2. **Embedded Player & Button:** Driven directly by the resolved Spotify Artist ID—requiring **zero** Spotify API calls or credentials.
3. **Discography Resolution:**
   * **Primary Provider:** Queries the **Spotify Web API** when `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` are configured on the server.
   * **Automatic Fallback:** Seamlessly falls back to the **MusicBrainz API** (free, keyless) if Spotify credentials are absent or fail.
   * **Filtering & Sorting:** Filters out compilations/live bootlegs to display official studio albums first, followed by singles/EPs.
4. **Fault Isolation & Server Cache:** Responses are cached in-memory on the Express server. If an external music provider fails, the error is isolated so the concert page never crashes.

```mermaid
flowchart TD
    Req[GET /api/artists/:id/music] --> Cache{In-Memory Cache Hit?}
    Cache -- Yes --> Return[Return Cached Music Payload]
    Cache -- No --> TM[Fetch Artist Links via Ticketmaster]
    
    TM --> HasSpID{Has Spotify Link?}
    HasSpID -- Yes --> ExtractID[Extract Spotify Artist ID]
    HasSpID -- No --> MBLink[Query MusicBrainz Relations]
    MBLink --> ExtractID
    
    ExtractID --> Creds{Server has Spotify Credentials?}
    Creds -- Yes --> SpDisc[Fetch Studio Albums & Singles via Spotify API]
    Creds -- No / Error --> MBDisc[Fallback: Fetch Release Groups via MusicBrainz API]
    
    SpDisc --> Store[Save in Server Memory Cache]
    MBDisc --> Store
    Store --> Return
```