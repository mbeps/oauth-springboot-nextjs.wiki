# **1. System Architecture Overview**

The application implements a **Stateless Session Architecture** using JSON Web Tokens (JWT) and Reference Tokens (Refresh Tokens). It decouples the **Resource Server** (Spring Boot) from the **Client** (Next.js), relying on HTTP-standard mechanisms (Cookies, Headers) rather than server-side sessions.

  * **Pattern:** Dual-Token Authentication (Access Token + Refresh Token).
  * **Transport Security:** Tokens are transported exclusively via `httpOnly`, `Secure` (production), `SameSite=Lax` cookies to mitigate XSS (Cross-Site Scripting).
  * **Persistence:** MongoDB is used for user profiles and stateful management of refresh tokens.

-----

# **2. Authentication Flows**

The system supports two distinct authentication strategies that converge into a unified session management flow.

## **2.1. OAuth 2.0 Authorization Code Flow**

The backend uses `spring-boot-starter-oauth2-client` to handle the OAuth handshake.

1.  **Initiation:** Client redirects user to `/oauth2/authorization/{provider}` (GitHub or Azure).
2.  **Callback Processing:** Spring Security intercepts the callback code, exchanges it for an ID Token/Access Token from the provider, and establishes an `OAuth2User` principal.
3.  **Attribute Normalisation:** The `OAuth2AttributeExtractor` standardises provider-specific claims (e.g., mapping GitHub's `login` and Azure's `preferred_username` to a common identifier).
4.  **Session Creation:** The `OAuth2AuthenticationSuccessHandler` generates the internal JWT and Refresh Token, sets them as cookies, and performs a client-side redirect to `/dashboard`.

## **2.2. Local Authentication Flow**

1.  **Registration:** The `/api/auth/signup` endpoint accepts credentials, hashes the password using `BCrypt`, and stores the user in MongoDB.
2.  **Login:** The `/api/auth/login` endpoint validates credentials. Upon success, it executes the same token generation logic as the OAuth handler, ensuring a consistent session structure regardless of the auth method.

-----

# **3. Token Specifications & Security**

The project implements a strict distinction between the "Access" token (stateless, short-lived) and the "Refresh" token (stateful, long-lived).

| Feature | Access Token (JWT) | Refresh Token (Opaque) |
| :--- | :--- | :--- |
| **Storage** | `httpOnly` Cookie (`jwt`) | `httpOnly` Cookie (`refresh_token`) |
| **Format** | Signed JWT (HMAC-SHA256) | Random UUID (Hashed in DB) |
| **Lifespan** | 15 Minutes (Configurable) | 7 Days (Configurable) |
| **Validation** | Cryptographic Signature Check | Database Lookup (Hash Check) |
| **Revocable?** | No (until expiry) or via Blacklist | Yes (Immediate deletion) |

## **JWT Payload Structure**

The `JwtService` embeds specific claims to allow the frontend and backend to identify the user without database lookups during the access token's life.

```json
{
  "sub": "user_login_or_email",
  "iat": 1618000000,
  "exp": 1618000900,
  "type": "access",
  "id": "user_unique_id",
  "name": "Display Name",
  "email": "user@example.com",
  "avatar_url": "https://..."
}
```

-----

# **4. Database Schema Design**

The persistence layer uses **MongoDB**. Below are the schema definitions for the three core collections.

## **4.1. Users Collection (`users`)**

Used primarily for local authentication. OAuth users are transient in memory unless a specific requirement forces persistence (not implemented in the current `OAuth2AuthenticationSuccessHandler`).

| Field | Type | Description | Indexing |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary Key. | Auto |
| `email` | `String` | Unique user email address. | **Unique** |
| `password` | `String` | BCrypt hashed password. | None |
| `name` | `String` | Full display name. | None |
| `avatarUrl` | `String` | URL to profile image. | None |
| `roles` | `List<String>` | Granted authorities (e.g., `["ROLE_USER"]`). | None |

## **4.2. Refresh Tokens Collection (`refresh_tokens`)**

This collection maintains the "session" state. It supports **Rotation** (detecting token theft) and **TTL Expiry** (auto-cleanup).

| Field | Type | Description | Indexing |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary Key. | Auto |
| `token` | `String` | The refresh token value (optionally SHA-256 hashed). | **Unique** |
| `username` | `String` | The subject (user) this token belongs to. | Indexed |
| `expiresAt` | `Date` | Timestamp when the token becomes invalid. | **TTL Index** (`expireAfterSeconds=0`) |
| `createdAt` | `Date` | Audit timestamp for creation. | None |
| `lastUsed` | `Date` | Timestamp of the last refresh operation. | None |

## **4.3. Invalidated Tokens Collection (`invalidated_access_tokens`)**

This acts as a "Blacklist" or "Deny List" for JWTs that have been logged out before their natural expiration.

| Field | Type | Description | Indexing |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary Key. | Auto |
| `token` | `String` | The raw JWT string (Access Token). | **Unique** |
| `username` | `String` | The user associated with the token. | None |
| `expiresAt` | `Date` | The original expiration time of the JWT. | **TTL Index** (`expireAfterSeconds=0`) |
| `invalidatedAt`| `Date` | When the logout occurred. | None |
| `reason` | `String` | Audit reason (e.g., "logout"). | None |

-----

# **5. Frontend Integration & Silent Refresh**

The frontend (Next.js) is designed to handle the stateless nature of the backend transparently.

**1. Middleware Protection (`middleware.ts`):**

  * Executes on the Edge/Server for Next.js.
  * Checks for the presence of the `jwt` cookie on protected routes (e.g., `/dashboard`).
  * **Note:** It does *not* validate the token cryptographically (as it lacks the secret key); it only checks existence. Full validation occurs on the backend.

**2. Axios Interceptor Strategy (`api-client.ts`):**

  * **Request Interceptor:** Passes credentials (cookies) automatically via `withCredentials: true`.
  * **Response Interceptor:** Implements a "Silent Refresh" queue.
    1.  Intersects `401 Unauthorized` responses.
    2.  Checks if the failed request was *already* a retry.
    3.  If not, it pauses the request and calls `POST /api/auth/refresh`.
    4.  If refresh succeeds (browser sends `refresh_token` cookie, backend returns 200 and sets new `jwt` cookie), it replays the original request.
    5.  If refresh fails, it redirects the user to the login page.

# **6. Security Configuration Details**

  * **CORS:** Configured in `SecurityConfig.java` to allow `http://localhost:3000` with `AllowedHeaders` (Content-Type, Authorization) and `AllowCredentials(true)`.
  * **CSRF:** Disabled in Spring Security. This is acceptable in this specific architecture because:
    1.  State changing operations rely on the Authorization Bearer token (extracted from the cookie).
    2.  Cookies are set with `SameSite=Lax`, which prevents cross-site POST requests from sending the cookies in most modern browsers.
  * **Token Rotation:** On every refresh request, the backend revokes the old refresh token and issues a new one. This ensures that if a refresh token is stolen, it is only useful until the legitimate user uses it, at which point the thief's token becomes invalid (or vice versa, alerting the user via a sudden logout).

# Architecture Overview
```mermaid
graph TD
    subgraph Client_Side ["Client Side (Browser)"]
        User[("User")]
        
        subgraph NextJS ["Next.js Frontend (Port 3000)"]
            UI["UI Components (Pages/Dashboard)"]
            Middleware["Middleware (Cookie Check)"]
            API_Client["Axios Client (Interceptors)"]
            AuthContext["Auth Context (State)"]
        end
    end

    subgraph Server_Side ["Server Side (Port 8080)"]
        subgraph SpringBoot ["Spring Boot Backend"]
            SecurityChain["Security Filter Chain"]
            AuthFilter["JWT Auth Filter"]
            OAuthHandler["OAuth2 Success Handler"]
            
            subgraph Controllers
                AuthCtrl["Auth Controller"]
                ApiCtrl["API Controller"]
            end
            
            subgraph Services
                JWT_Svc["JWT Service"]
                Refresh_Svc["Refresh Token Store"]
                Local_Svc["Local Auth Service"]
            end
        end
        
        subgraph Database ["MongoDB"]
            Coll_Users[("Users Collection")]
            Coll_Refresh[("Refresh Tokens (TTL)")]
            Coll_Invalid[("Invalidated Tokens (TTL)")]
        end
    end

    subgraph External ["Identity Providers"]
        GitHub["GitHub OAuth"]
        Azure["Microsoft Entra ID"]
    end

    %% Flows
    User --> UI
    UI --> API_Client
    
    %% Authentication Request
    API_Client -- "1. Login (Credentials)" --> AuthCtrl
    UI -- "1. Login (OAuth Redirect)" --> SecurityChain
    SecurityChain <--> GitHub
    SecurityChain <--> Azure
    
    %% Token Generation
    OAuthHandler -- "2. Generate Tokens" --> JWT_Svc
    AuthCtrl -- "2. Generate Tokens" --> JWT_Svc
    
    %% Persistence
    AuthCtrl --> Local_Svc
    Local_Svc --> Coll_Users
    OAuthHandler --> Refresh_Svc
    AuthCtrl --> Refresh_Svc
    Refresh_Svc -- "3. Store Refresh Token" --> Coll_Refresh
    
    %% Response
    OAuthHandler -- "4. Set httpOnly Cookies (JWT + Refresh)" --> UI
    AuthCtrl -- "4. Set httpOnly Cookies" --> API_Client
    
    %% Protected Request
    API_Client -- "5. API Request + Cookies" --> AuthFilter
    AuthFilter -- "6. Validate JWT / Check Blacklist" --> Refresh_Svc
    Refresh_Svc <--> Coll_Invalid
    AuthFilter --> ApiCtrl
    
    %% Token Refresh
    API_Client -- "7. 401 Intercept -> /refresh" --> AuthCtrl
    AuthCtrl -- "8. Validate & Rotate" --> Refresh_Svc
    Refresh_Svc <--> Coll_Refresh
```