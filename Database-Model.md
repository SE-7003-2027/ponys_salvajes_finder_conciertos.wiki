# Database Model & Schema (`PostgreSQL`) 🗄️

Concert Finder uses **PostgreSQL** (`concert_finder` database) for persistent storage of user accounts and encrypted OAuth credentials, combined with external API hydration for transient concert and discography data.

## 1. Entity-Relationship Diagram (Mermaid ERD)

```mermaid
erDiagram
    ACCOUNT {
        serial id PK "Auto-incrementing primary key"
        varchar(100) first_name "NOT NULL - User first name"
        varchar(100) last_name "NOT NULL - User last name"
        varchar(150) email UK "UNIQUE NOT NULL - Login email"
        varchar(255) password "NOT NULL - Hashed password"
        varchar(255) spotify_id UK "UNIQUE NULLABLE - Linked Spotify User ID"
        text spotify_access_token "NULLABLE - AES-encrypted OAuth access token"
        text spotify_refresh_token "NULLABLE - AES-encrypted OAuth refresh token"
    }

    SPOTIFY_API_PROFILE {
        string spotify_id PK "External Spotify ID"
        array top_artists "Fetched dynamically via OAuth token"
    }

    TICKETMASTER_EVENTS {
        string event_id PK "External Ticketmaster ID"
        string artist_id "Resolved artist identifier"
        string venue "Concert venue & city"
        date event_date "Scheduled tour date"
    }

    ACCOUNT ||--o| SPOTIFY_API_PROFILE : "authenticates via OAuth"
    SPOTIFY_API_PROFILE ||--o{ TICKETMASTER_EVENTS : "drives recommendations"
```

---

## 2. Table Definitions (`server/schema.sql`)

| Column | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY` | Unique internal identifier for each registered user. |
| `first_name` | `VARCHAR(100)` | `NOT NULL` | User's given name. |
| `last_name` | `VARCHAR(100)` | `NOT NULL` | User's family name. |
| `email` | `VARCHAR(150)` | `UNIQUE NOT NULL` | Primary email used for local login and account matching. |
| `password` | `VARCHAR(255)` | `NOT NULL` | Encrypted/hashed user password. |
| `spotify_id` | `VARCHAR(255)` | `UNIQUE` | Unique Spotify account identifier linked during OAuth callback. |
| `spotify_access_token` | `TEXT` | `NULLABLE` | Encrypted token used to query user's top artists. |
| `spotify_refresh_token` | `TEXT` | `NULLABLE` | Encrypted token used to renew expired Spotify sessions. |

---

## 3. Local Initialization Commands
To initialize the schema on a fresh PostgreSQL installation:
```bash
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'admin';"
sudo -u postgres createdb concert_finder
sudo -u postgres psql -d concert_finder -f server/schema.sql
```