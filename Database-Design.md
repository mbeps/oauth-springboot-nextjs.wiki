The project uses **MongoDB**. This is a NoSQL database that stores data in flexible, JSON-like documents. The application defines three main collections (tables).

# **1. Users Collection**

**Collection Name:** `users`
**Purpose:** Stores user profiles. This is primarily used for the "Email & Password" login method. OAuth users are typically transient and exist in the token, but this collection can store them if you extend the logic.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | The unique identifier for the document (Primary Key). |
| `email` | String | The user's email address. It has a **unique index**, so two users cannot have the same email. |
| `password` | String | The user's password. It is hashed using BCrypt before storage for security. |
| `name` | String | The user's full display name. |
| `avatarUrl` | String | A link to the user's profile picture. |
| `roles` | List\<String\> | A list of permissions, such as `["ROLE_USER"]`. This controls what the user can access. |

# **2. Refresh Tokens Collection**

**Collection Name:** `refresh_tokens`
**Purpose:** Manages long-lived sessions. When a user logs in, a refresh token is saved here. It allows the user to get new access tokens without logging in again.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | The unique identifier for the document. |
| `token` | String | The actual refresh token string. It has a **unique index** to ensure no duplicates. |
| `username` | String | The username (or email) associated with this token. It is indexed for fast lookups. |
| `expiresAt` | Instant | The date and time when the token expires. This field uses a **TTL (Time-To-Live) index**. MongoDB automatically deletes the document after this time passes. |
| `createdAt` | Instant | The timestamp when the token was first created. |
| `lastUsed` | Instant | The timestamp when the token was last used to refresh a session. |

# **3. Invalidated Tokens Collection**

**Collection Name:** `invalidated_access_tokens`
**Purpose:** Acts as a "blocklist" for access tokens. When a user logs out, their valid access token is added here. The backend checks this list to reject requests from logged-out users.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | The unique identifier for the document. |
| `token` | String | The raw JWT access token string. It has a **unique index**. |
| `username` | String | The user who owned the token. |
| `expiresAt` | Instant | The original expiration time of the access token. This uses a **TTL index**. The document is automatically deleted once the token would have expired naturally. |
| `invalidatedAt` | Instant | The timestamp when the user logged out. |
| `reason` | String | The reason for invalidation (e.g., "logout"). |

-----

# **4. Database Diagram**

This diagram illustrates the schema structure and the logical links between collections.

```mermaid
classDiagram
    direction LR
    
    class User {
        +String id
        +String email
        +String password
        +String name
        +String avatarUrl
        +List~String~ roles
    }

    class RefreshToken {
        +String id
        +String token
        +String username
        +Instant expiresAt
        +Instant createdAt
        +Instant lastUsed
    }

    class InvalidatedToken {
        +String id
        +String token
        +String username
        +Instant expiresAt
        +Instant invalidatedAt
        +String reason
    }

    User "1" --> "0..*" RefreshToken : identified by username/email
    User "1" --> "0..*" InvalidatedToken : identified by username/email
```