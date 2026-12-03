# CodeGuard-AI — Architecture Notes

## High-level architecture

```mermaid
flowchart TD
    B[User's browser] --> V[React + Vite client<br/>Vercel]
    V -->|HTTPS / JSON| E[Node.js + Express API<br/>Render]
    E --> M[Authentication middleware<br/>JWT verification]
    M --> R[Review endpoint / service]
    R --> G[Google Gemini API]
    R --> L[Local analysis fallback]
    E <--> D[(MongoDB Atlas)]
    G --> R
    L --> R
    R --> E
    E --> V
```

## Main responsibilities

- **React + Vite client:** authentication screens, code editor, language selection, source-file upload, review output, issue navigation, history, and settings.
- **Express API:** receives frontend requests, applies backend middleware, handles authentication and review endpoints, and coordinates persistence and analysis.
- **MongoDB Atlas:** stores user accounts and saved review records.
- **Gemini API:** provides AI-assisted code-review feedback when configured and available.
- **Local analyzer:** provides a fallback review path when Gemini is unavailable or not configured.
- **Vercel / Render:** host the frontend and backend separately.

## Typical code-review request

1. User enters code or uploads a supported source file in the browser.
2. The client sends a `POST /api/reviews` request with `language` and `code`.
3. The request includes the user's JWT in the Authorization header.
4. The backend runs the review flow (Gemini when available, with local fallback behavior).
5. The backend stores the review for the authenticated user.
6. The API returns a structured review object.
7. The UI displays the score, issues, severity, line references, and suggestions.

## Authentication flow

1. The client sends registration or login details to the auth endpoint.
2. The backend validates the request and uses bcryptjs for password hashing/verification.
3. On successful authentication, the backend returns a JWT and user information.
4. The client uses the token in the Authorization header for protected review requests.
5. The backend verifies the token before allowing access to protected data.

## Configuration

- Frontend: `VITE_API_URL`
- Backend: `MONGODB_URI`, `JWT_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `CORS_ORIGIN`

Do not commit `.env` files or real credentials.
