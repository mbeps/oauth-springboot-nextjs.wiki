A modern full-stack OAuth 2.0 authentication application built with Next.js 15 and Spring Boot 4.0.3, architected as a three-service system: a standalone **Auth Service** (Spring Boot, port 8081) managing all OAuth2 flows and JWT signing, a stateless **Backend API** (Spring Boot, port 8080) verifying tokens only, and a **Next.js frontend** (port 3000). This system showcases secure OAuth integration with **GitHub** and **Microsoft Entra ID**, along with optional email/password authentication, protected routes, and seamless user authentication with RS256 asymmetric JWT signing.

The application implements a dual-token authentication system with short-lived access tokens and long-lived refresh tokens, both stored as httpOnly cookies to prevent XSS attacks. The auth service owns all identity logic—OAuth2 flows, RS256 JWT signing with an RSA private key, and MongoDB storage for token lifecycle management—whilst the backend API remains stateless, verifying JWTs only via the JWKS public key endpoint. CORS is properly configured to enable secure cross-origin communication across all services, whilst automatic token refresh mechanisms ensure uninterrupted user sessions without requiring re-authentication.

# Features

## Authentication and Authorisation
The application provides comprehensive OAuth 2.0 authentication with flexible provider support:
- **Dynamic OAuth Provider Support**: GitHub and/or Microsoft Entra ID (Azure AD) with runtime selection
- Providers are dynamically discovered from backend configuration and exposed via `/api/auth/providers` endpoint
- Frontend automatically detects enabled providers and renders login buttons accordingly
- **Email/Password Authentication**: Optional local authentication that can be enabled/disabled via configuration
- Provider-agnostic authentication with Spring Security OAuth2 Client
- Users can log out securely with complete token invalidation
- Automatic token refresh maintains session continuity
- Client-side authentication state management

## JWT Token Management
Secure token generation, validation, and lifecycle management with RS256 asymmetric signing:
- **RS256 RSA asymmetric signing**: Auth service signs tokens with an RSA private key; backend verifies using the public key fetched from the JWKS endpoint
- Only the auth service can sign valid tokens (holds the RSA private key); if the backend is compromised, no valid tokens can be created
- Dual-token system with access tokens (15 minutes by default) and refresh tokens (7 days by default)
- Automatic token generation upon successful authentication
- Token validation on protected endpoints
- Custom JWT claims with user information (ID, username, email, avatar) and token type identifier
- Token expiry handling and validation
- Automatic access token refresh using refresh tokens
- Refresh token rotation for enhanced security
- Persistent refresh token storage in MongoDB (auth service only)

## Protected Routes and Endpoints
Comprehensive route-level and API-level security:
- **Frontend Protected Routes**: Dashboard accessible only to authenticated users
- Middleware validates JWT tokens before granting access
- Automatic redirection to login for unauthorised access attempts
- **Backend Protected Endpoints**: User profile retrieval, protected data access, and authenticated action endpoints
- Request validation using JWT tokens
- Real-time feedback via toast notifications

## Token Invalidation and Session Management
Secure session termination and cleanup:
- Access token invalidation on logout
- Refresh token revocation from database
- Cookie deletion on logout
- Automatic cleanup of expired tokens via MongoDB TTL indexes

## User Profile Management
Authenticated users can view their profile information:
- Display OAuth provider profile details (GitHub or Microsoft)
- View user avatar and username
- Access user ID and email information

## Public Endpoints
Health check and discovery endpoints for monitoring:
- Public health check endpoint
- Authentication status verification
- Provider discovery endpoint
- No authentication required

# Requirements
These are the requirements needed to run the project:
- Node.js 22 LTS or higher
- Java 21 or higher
- MongoDB 4.4 or higher (required for the auth service only; backend API is stateless with no database)
- OAuth Application credentials for one or both providers (configured in the auth service):
  - **GitHub OAuth Application** (Client ID and Client Secret)
  - **Microsoft Entra ID App Registration** (Client ID, Client Secret, and Tenant ID)

# Stack
These are the main technologies used in this project:

## Front-End
- [**TypeScript**](https://www.typescriptlang.org/): A strongly typed superset of JavaScript that enhances code quality and developer productivity through static type checking.
- [**Next.js**](https://nextjs.org/): A React framework with App Router for building server-side rendered and statically generated web applications.
- [**React.js**](https://react.dev/): A JavaScript library for building user interfaces with component-based architecture.
- [**Tailwind CSS**](https://tailwindcss.com/): A utility-first CSS framework for rapidly building custom user interfaces.
- [**Shadcn UI**](https://ui.shadcn.com/): A collection of accessible and customisable React components built with Radix UI and Tailwind CSS.
- [**Axios**](https://axios-http.com/): A promise-based HTTP client for making API requests with interceptors for token management.

## Auth Service
- [**Java**](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html): An object-oriented programming language with strong typing and extensive libraries.
- [**Spring Boot**](https://spring.io/projects/spring-boot): A framework for building production-ready applications with minimal configuration. This project uses Spring Boot 4.0.3 with updated starters: `spring-boot-starter-webmvc` (replacing `spring-boot-starter-web`) and `spring-boot-starter-security-oauth2-client` (replacing `spring-boot-starter-oauth2-client`).
- [**Spring Security**](https://spring.io/projects/spring-security): Comprehensive security framework providing authentication and authorisation.
- [**Spring Security OAuth2 Client**](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/index.html): OAuth 2.0 client implementation for handling provider callbacks and authorization.
- [**Spring Data MongoDB**](https://spring.io/projects/spring-data-mongodb): Provides integration with MongoDB for token persistence and user storage with Spring Boot 4.0.3 UUID representation support.
- [**JJWT**](https://github.com/jwtk/jjwt): Java JWT library for creating and parsing JSON Web Tokens with RS256 RSA signing.
- [**Gradle**](https://gradle.org/): Build automation tool for dependency management and project building.

## Backend API (Stateless)
- [**Java**](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html): An object-oriented programming language with strong typing and extensive libraries.
- [**Spring Boot**](https://spring.io/projects/spring-boot): A framework for building production-ready applications with minimal configuration. Uses `spring-boot-starter-webmvc` and `spring-boot-starter-security` (no OAuth2 client or database starters).
- [**Spring Security**](https://spring.io/projects/spring-security): Comprehensive security framework providing authentication and authorisation (verification only, no OAuth2 client).
- [**Spring RestClient**](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html): Modern HTTP client (Spring Boot 4.0 standard) for fetching the JWKS endpoint from the auth service, replacing deprecated RestTemplate.
- [**JJWT**](https://github.com/jwtk/jjwt): Java JWT library for parsing and validating JSON Web Tokens with JWKS public key verification.
- [**Gradle**](https://gradle.org/): Build automation tool for dependency management and project building.
- **Note**: No database; backend is stateless and verifies JWTs only via fetching the public key from the auth service's JWKS endpoint on startup.

## Database
- [**MongoDB**](https://www.mongodb.com/): NoSQL database for storing refresh tokens and invalidated access tokens with TTL-based expiry.
