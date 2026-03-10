# MongoDB Database Design

This document describes the MongoDB collections used by the **Auth Service** in the project. The backend API is stateless and does not use a database.

---

## Collections Overview

The auth service relies on three collections, each represented by a Spring Data `@Document` entity.  There are no SQL tables. All relationships are maintained in application code via shared field values rather than database-level foreign keys.

### `users`
- **Purpose:** Stores local user credentials and profile information when the `app.security.local-auth.enabled` feature flag is on.
- **Fields:**
  - `id` (`String`) – MongoDB ObjectId (primary key, generated automatically).
  - `email` (`String`) – login identifier; must be unique.
  - `password` (`String`) – BCrypt hash of the user's password.
  - `name` (`String`) – display name.
  - `avatarUrl` (`String`, optional) – profile picture URL.
  - `roles` (`List<String>`) – granted authority strings (e.g. `"ROLE_USER"`).
- **Indexes:**
  - **Unique** index on `email` ensures no two accounts share the same address.

### `refresh_tokens`
- **Purpose:** Persists long‑lived refresh tokens used during access token renewal. Supports optional hashing and rotation.
- **Fields:**
  - `id` (`String`) – ObjectId primary key.
  - `token` (`String`) – raw token or SHA‑256 hash (configurable). Indexed unique.
  - `username` (`String`) – the email of the associated `users` document.
  - `expiresAt` (`Instant`) – expiration timestamp; TTL index cleans up expired docs.
  - `createdAt` (`Instant`) – timestamp of token creation.
  - `lastUsed` (`Instant`) – updated on each successful refresh request.
- **Indexes:**
  - **Unique** index on `token`.
  - **TTL** index on `expiresAt` with `expireAfterSeconds: 0`.

### `invalidated_access_tokens`
- **Purpose:** Temporary blacklist of access tokens that were revoked (typically at logout) but have not yet expired naturally.
- **Fields:**
  - `id` (`String`) – ObjectId primary key.
  - `token` (`String`) – raw JWT string; unique.
  - `username` (`String`) – email of the token owner.
  - `expiresAt` (`Instant`) – the JWT’s normal expiration; TTL index removes entries when reached.
  - `invalidatedAt` (`Instant`) – when the token was blacklisted.
  - `reason` (`String`) – reason for invalidation (currently always `"logout"`).
- **Indexes:**
  - **Unique** index on `token`.
  - **TTL** index on `expiresAt` with `expireAfterSeconds: 0`.

---

## Relationships & References

No database‑level foreign keys exist; relationships are implicit. The `username` field in the `refresh_tokens` and `invalidated_access_tokens` collections corresponds to the `email` field in `users`. Application code resolves these references when needed (e.g., during token rotation or logout). This design avoids joins or transactions but places the onus on the service layer to maintain consistency.

## Normalization Notes

- The schema is intentionally denormalized and minimal. Each collection stores only the data required for its specific purpose.
- Identifiers are duplicated (email stored in multiple collections) rather than referenced by ObjectId – simplifying lookups at the cost of some redundancy. This is acceptable given the small number of related records per user and the lack of cross‑collection queries.
- TTL indexes performing automatic expiration avoid manual cleanup processes.
- Refresh tokens may be hashed before storage which means the `token` field contents are non‑reversible hashes; uniqueness is still enforced.

## ER Diagram

```mermaid
classDiagram
    class Users {
        ObjectId id*
        String email*
        String password
        String name
        String avatarUrl
        Array roles
    }
    class RefreshTokens {
        ObjectId id*
        String token*
        String username
        Instant expiresAt
        Instant createdAt
        Instant lastUsed
    }
    class InvalidatedAccessTokens {
        ObjectId id*
        String token*
        String username
        Instant expiresAt
        Instant invalidatedAt
        String reason
    }
    Users "1" --> "*" RefreshTokens : username
    Users "1" --> "*" InvalidatedAccessTokens : username```
