# Environments, Configuration & Troubleshooting 🌐

## 1. Environment Matrix

| Environment | Git Branch | Frontend URL | Backend URL | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Development (`dev`)** | `feat/*` | `http://127.0.0.1:5173` | `http://localhost:3000` | Local feature development, unit testing, and OAuth testing. |
| **Integration (`sprint`)** | `feat/sprint-three-*` | `http://127.0.0.1:5173` | `http://localhost:3000` | Sprint-level integration and peer review before merging to `main`. |
| **Staging / Main** | `main` | Stable Release Build | Stable API Build | Validated milestone delivery at the end of each two-week Sprint. |

### Promotion Flow
```text
feat/<feature-name>  ──(PR + Review)──►  feat/sprint-three-music-service-integration  ──(Sprint PR)──►  main
```

---

## 2. Environment Variables Reference

| File | Variable | Purpose |
| :--- | :--- | :--- |
| `client/.env` | `VITE_API_URL` | Base URL for the Express backend (`http://localhost:3000`). |
| `client/.env` | `VITE_TICKETMASTER_API_KEY` | Public key for client-side Ticketmaster event queries. |
| `client/.env` | `VITE_SPOTIFY_CLIENT_ID` | Public OAuth Client ID for initiating Spotify login redirects. |
| `server/.env` | `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_NAME` | Local PostgreSQL connection parameters (`concert_finder`). |
| `server/.env` | `JWT_SECRET` | Secret key used to sign and verify session JSON Web Tokens. |
| `server/.env` | `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET` | Shared team credentials for server-to-server Spotify API calls. |
| `server/.env` | `SPOTIFY_REDIRECT_URI` | Must match `http://127.0.0.1:5173/spotify/callback`. |
| `server/.env` | `ENCRYPTION_KEY` | 32-character secret key for encrypting user Spotify tokens in PostgreSQL. |
| `server/.env` | `TICKETMASTER_API_KEY` | Server-side key used by `/api/artists/:id/music` to resolve external links. |

---

## 3. Common Troubleshooting Guide

| Error / Symptom | Root Cause | Solution |
| :--- | :--- | :--- |
| `client_id: Invalid` on Spotify Redirect | Missing `client/.env` or Vite server was not restarted after creating `.env`. | Copy `client/.env.example` to `client/.env`, paste the team's `VITE_SPOTIFY_CLIENT_ID`, and restart `npm run dev`. |
| `INVALID_CLIENT: Invalid redirect URI` | Accessing the web app via `http://localhost:5173` instead of `127.0.0.1`. | Always open the browser at **`http://127.0.0.1:5173`**. |
| `SyntaxError: Unexpected token 'T', "The user i"...` | Spotify returned `"The user is not registered in the developer dashboard"`. | Ask the Spotify app admin to add your Spotify email under **User Management** in the Spotify Developer Dashboard. |
| `Authentication Failed` / DB Connection Error | PostgreSQL service is stopped or `concert_finder` schema is missing. | Run `sudo systemctl start postgresql` and execute `sudo -u postgres psql -d concert_finder -f server/schema.sql`. |