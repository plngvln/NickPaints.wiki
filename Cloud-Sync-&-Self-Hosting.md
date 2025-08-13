---

### Wiki Page: Cloud Sync & Self-Hosting (`Cloud-Sync-&-Self-Hosting.md`)

# Cloud Sync & Self-Hosting Guide

This page is for advanced users and community administrators who want to understand the architecture of the NickPaints cloud system or wish to host their own backend server for full control and privacy.

---

## How Cloud Sync Works

NickPaints uses a custom backend API to store and serve player paints. This architecture allows any player with the mod to see another's custom design, creating a shared cosmetic experience.

*   **Authentication:** To save a paint, a player must have a valid, active Minecraft session. The mod sends the session's `accessToken` to the backend. The backend then validates this token directly with Mojang's authentication servers. This critical step ensures that only licensed players can upload paints and that a user can only modify the paint associated with their own account. **Passwords are never handled, sent, or stored.**
*   **Storage:** The backend's primary function is to maintain a simple database mapping a player's **UUID** to their chosen **gradient string**.
*   **Fetching:** When you encounter players in-game, your client asynchronously requests their paints from the server in batches. To minimize network traffic and API calls, this data is cached locally for the duration of your game session. If a player has no paint stored, that negative result is also cached to prevent repeated, unnecessary requests.

---

## <img src="https://img.shields.io/badge/Self--Hosting_Principles-orange?style=for-the-badge" alt="Self-Hosting Principles">

Instead of providing a specific server implementation, this guide outlines the principles and API contract required to build a compatible backend. This allows communities to use any technology stack they prefer (e.g., Node.js, Python, Go, Rust) while ensuring compatibility with the mod.

### Core Components
A self-hosted backend requires three main components:

1.  **A Web Server:** An application capable of handling HTTP requests (e.g., built with Express.js, Flask, etc.).
2.  **A Database:** A simple key-value or relational database to store the `UUID -> paint` mapping (e.g., SQLite, PostgreSQL, Redis).
3.  **An API:** Two specific endpoints that the mod will communicate with.

---

## API Specification

Your backend must implement the following two endpoints precisely as described.

### 1. Save/Update a Paint

This endpoint is used to create or update a player's gradient string. It is protected by Mojang session validation.

| | |
| :--- | :--- |
| **Path** | `/paint` |
| **Method** | `POST` |
| **Request Body** | `application/json` |

#### Request Body Format
```json
{
  "uuid": "player-minecraft-uuid-string",
  "paint": "the-gradient-string-e.g.-#ff0000,#0000ff",
  "accessToken": "the-current-mojang-session-token"
}
```

#### Server Logic
1.  Receive the request.
2.  **Validate Input:** Check that the `uuid` is a valid UUID format, the `paint` string is a reasonable length (e.g., <= 256 characters), and the `accessToken` exists.
3.  **Validate Mojang Session:** Send a `POST` request to `https://authserver.mojang.com/validate` with the received `accessToken`.
    - If Mojang's server responds with a success status (HTTP `204 No Content`), the token is valid.
    - If it responds with an error (e.g., HTTP `403 Forbidden`), the token is invalid.
4.  **On Successful Validation:** Store the `uuid` and `paint` in the database. An `INSERT OR REPLACE` (upsert) operation is recommended.
5.  **Respond** with the appropriate HTTP status code.

#### Responses
*   **`200 OK`**: The paint was successfully validated and saved.
*   **`400 Bad Request`**: The request body was malformed or missing required fields.
*   **`403 Forbidden`**: The provided `accessToken` was invalid according to Mojang's servers.

---

### 2. Fetch Multiple Paints (Batch Request)

This endpoint is used to efficiently retrieve the paints for multiple players at once. It does not require authentication.

| | |
| :--- | :--- |
| **Path** | `/paints` |
| **Method** | `POST` |
| **Request Body** | `application/json` |

#### Request Body Format
```json
{
  "uuids": [
    "player1-uuid-string",
    "player2-uuid-string",
    ...
  ]
}
```

#### Server Logic
1.  Receive the request.
2.  **Validate Input:** Ensure `uuids` is an array of validly formatted UUID strings. It's also wise to limit the maximum array size (the mod sends batches of up to 30).
3.  **Query Database:** Fetch all records from the database where the `uuid` matches any of the UUIDs in the provided array.
4.  **Respond** with the found records.

#### Response Format (200 OK)
Return a JSON array of objects. Each object should contain the `uuid` and its corresponding `paint`. If a requested UUID is not found in the database, it should simply be omitted from the response array.
```json
[
  {
    "uuid": "player1-uuid-string",
    "paint": "#ff0000,#0000ff"
  },
  {
    "uuid": "player2-uuid-string",
    "paint": "rainbow(3000)"
  }
]
```

---

## <img src="https://img.shields.io/badge/Security_Best_Practices-red?style=for-the-badge" alt="Security">

If you host your own backend, you are responsible for its security.

*   **HTTPS is Mandatory:** Never run a production service over plain HTTP. Use a reverse proxy like **Nginx** or Caddy to handle traffic and enable free, automated SSL certificates from **Let's Encrypt**.
*   **Use a Reverse Proxy:** Do not expose your application server (e.g., Node.js) directly to the internet. A reverse proxy adds a critical layer of security and can handle load balancing and SSL termination.
*   **Implement Rate Limiting:** Protect your server from spam and denial-of-service attacks by limiting the number of requests an IP address can make in a given timeframe.
*   **Use an API Key:** As an additional security layer, require a secret API key to be sent in a custom header (e.g., `X-API-Key`). This helps ensure that requests are coming from the mod itself and not from unauthorized bots.

## Mod Configuration

Once your server is running, you must create a custom build of the mod:
1.  In the mod's source code, open `CloudSyncManager.java`.
2.  Change the `BASE_URL` constant to your server's public domain (e.g., `https://api.yourdomain.com`).
3.  If you implemented an API key, set the `API_KEY` constant to match your server's secret key.
4.  Recompile the mod. All players in your community must use this custom-configured version to connect to your server.
