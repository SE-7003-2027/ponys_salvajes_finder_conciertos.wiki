# Authentication & Session Management 🔐

Concert Finder implements a dual authentication architecture supporting both traditional email/password credentials and **Spotify OAuth 2.0** social login.

## 1. Local Authentication & JWT Persistence
* **Password Security:** User passwords are never stored in plain text; credentials are encrypted/hashed prior to insertion into the PostgreSQL `account` table.
* **Stateless Sessions (JWT):** Upon successful login or registration, the Express server signs a JSON Web Token using `JWT_SECRET`.
* **Client Persistence:** The frontend stores the token and attaches it to the `Authorization: Bearer <token>` header via `client/src/services/http.ts` for all protected API requests.

## 2. Spotify OAuth 2.0 & Token Encryption
To generate personalized concert recommendations (`GET /api/spotify/top-artists`), the backend links the user's account with their Spotify profile:
* **Token Encryption at Rest:** Spotify `access_token` and `refresh_token` strings are encrypted using `ENCRYPTION_KEY` (AES symmetric encryption) before being saved in PostgreSQL (`spotify_access_token`, `spotify_refresh_token`).
* **Strict Loopback Redirect URI:** Due to Spotify's OAuth 2.0 security policies, local development strictly uses `http://127.0.0.1:5173/spotify/callback` instead of `localhost`.
* **Development Mode Whitelisting:** While the Spotify app is in Development Mode, developer emails must be registered under **User Management** in the Spotify Developer Dashboard.

---

## 🔄 Authentication & OAuth Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuario
    participant Client as React SPA (127.0.0.1:5173)
    participant Server as Express API (:3000)
    participant DB as PostgreSQL (concert_finder)
    participant Spotify as Spotify OAuth / Web API

    User->>Client: Clicks "Continue with Spotify"
    Client->>Spotify: Redirects with client_id & redirect_uri
    User->>Spotify: Authorizes permissions
    Spotify-->>Client: Redirects to /spotify/callback?code=AUTH_CODE
    Client->>Server: Exchanges code via Backend OAuth Endpoint
    Server->>Spotify: POST /api/token (code + client_secret)
    Spotify-->>Server: Returns access_token & refresh_token
    Server->>Spotify: GET /v1/me (Fetch Spotify User Profile)
    Spotify-->>Server: Returns spotify_id & email
    Server->>Server: Encrypts tokens with ENCRYPTION_KEY
    Server->>DB: UPSERT INTO account (spotify_id, encrypted tokens)
    DB-->>Server: Confirms account record
    Server-->>Client: Returns signed JWT & session payload
    Client->>User: Redirects to /home (Authenticated state)
```

---

## 📡 Authentication & User Endpoints

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Creates a new user account in PostgreSQL. | No |
| `POST` | `/api/auth/login` | Validates credentials and returns a signed JWT. | No |
| `GET` | `/api/spotify/callback` | Processes Spotify OAuth code, encrypts tokens, and links account. | No |
| `GET` | `/api/spotify/top-artists` | Fetches the user's top artists from Spotify using stored tokens. | Yes (`JWT`) |