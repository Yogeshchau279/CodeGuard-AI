# CodeGuard-AI — AI-Powered Code Review Platform

CodeGuard-AI is a full-stack web application that helps developers review source code, identify common code-quality issues, and understand possible improvements. Users can paste code or upload a source file, select a programming language, and view a structured review with issue severity, line references, and recommendations.

**Live application:** https://code-guard-ai-pi.vercel.app/  
**Backend API:** https://codeguard-ai-nwx9.onrender.com  
**Repository:** https://github.com/Yogeshchau279/CodeGuard-AI

> CodeGuard-AI provides review assistance. Its findings are suggestions and should be checked by a developer; they are not a guarantee that code is error-free or secure.

## Screenshots

### Sign in
![CodeGuard-AI sign-in page](docs/screenshots/login.png)

### Code review workspace
![CodeGuard-AI dashboard](docs/screenshots/dashboard.png)

### Review history
![CodeGuard-AI review history](docs/screenshots/history.png)

## Features

- **Code review workspace:** paste and edit source code in the browser.
- **18 language options:** JavaScript, TypeScript, Java, Python, C, C++, C#, Go, PHP, Ruby, Kotlin, Swift, Rust, SQL, HTML, CSS, Bash, and JSON.
- **Source-file upload:** upload supported source-code files up to 5 MB; the application detects the language from the file extension.
- **AI-assisted review:** optional Google Gemini analysis.
- **Local analysis fallback:** the application can provide local rule-based analysis when the Gemini service is unavailable or not configured.
- **Structured findings:** review score, detected issues, severity, line references, and recommendations.
- **Line navigation:** select an issue to move to its referenced line in the editor.
- **Account system:** user registration, login, and logout.
- **Review history:** view analyses saved to the signed-in user's account.
- **Settings and connection status:** view account/session information and API/database/AI connection indicators.
- **Light and dark appearance:** switch the workspace theme.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| AI integration | Google Gemini API |
| Authentication | JSON Web Token (JWT), bcryptjs |
| Backend protection | Helmet, CORS, express-rate-limit |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas (database) |
| Development tools | Git, GitHub, VS Code, npm |

## Architecture

```mermaid
flowchart TD
    U[Developer / Browser] --> FE[React + Vite frontend<br/>Deployed on Vercel]
    FE -->|HTTPS REST requests<br/>JWT for protected routes| API[Express API<br/>Deployed on Render]
    API --> AUTH[Authentication<br/>JWT + bcryptjs]
    API --> REVIEW[Code review service]
    REVIEW --> GEM[Google Gemini API]
    REVIEW --> LOCAL[Local analysis fallback]
    API <--> DB[(MongoDB Atlas<br/>Users + review history)]
    GEM --> REVIEW
    LOCAL --> REVIEW
    REVIEW --> API
    API -->|JSON response| FE
    FE --> OUT[Review score, issues,<br/>severity, line numbers,<br/>recommendations]
```

See [the architecture notes](docs/ARCHITECTURE.md) for the request flow.

## Application flow

1. A user registers or signs in.
2. The frontend stores the returned authentication token for subsequent protected requests.
3. The user selects a language and pastes code, or uploads a supported source file.
4. The frontend sends the language and code to the Express API.
5. The backend performs the configured review flow, using Gemini when available and the local analyzer as a fallback.
6. The review result is returned to the frontend and saved in MongoDB for the signed-in user.
7. The user views findings, follows line references, and revisits saved reviews from Review History.

## Local setup

### Prerequisites

- Node.js and npm
- A MongoDB database (for example, MongoDB Atlas)
- A Google Gemini API key if you want Gemini-powered analysis

### 1. Clone the repository

```bash
git clone https://github.com/Yogeshchau279/CodeGuard-AI.git
cd CodeGuard-AI
```

### 2. Configure the backend

Create `server/.env` using the variable names below. Use your own values; never commit real secrets.

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_configured_gemini_model
CORS_ORIGIN=http://localhost:5173
```

### 3. Configure the frontend

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Use the backend's actual local port if it differs from `5000`.

### 4. Install dependencies and run

Open two terminals:

```bash
# Terminal 1 — backend
cd server
npm install
npm run dev
```

```bash
# Terminal 2 — frontend
cd client
npm install
npm run dev
```

If a script name differs in either `package.json`, use the script defined in that file.

## Deployment

The current deployment uses:

- **Frontend:** Vercel — `https://code-guard-ai-pi.vercel.app/`
- **Backend:** Render — `https://codeguard-ai-nwx9.onrender.com`
- **Database:** MongoDB Atlas

Configure the frontend's `VITE_API_URL` to point to the deployed backend API base URL, and configure the backend's `CORS_ORIGIN` to the exact deployed frontend origin. Keep API keys, database credentials, and JWT secrets in the hosting provider's environment-variable settings, not in source control.

The Render free instance may spin down after inactivity, so its first request after a quiet period can take longer.

## API overview

The following routes are visible in the application integration:

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/health` | Check API and configured service status |
| GET | `/api/reviews` | Retrieve the signed-in user's review history |
| POST | `/api/reviews` | Submit code for review |

Protected review requests send the JWT in the `Authorization: Bearer <token>` header.

## Security and configuration notes

- Passwords are hashed using bcryptjs before storage.
- JWT is used to authenticate protected API requests.
- Helmet, CORS configuration, and request rate limiting are included in the backend.
- Environment files and secrets should remain outside Git.
- Do not expose your Gemini API key, MongoDB URI, or JWT secret in screenshots, commits, or public issue reports.

## Known limitations

- AI-generated findings can be incomplete or incorrect; developers should verify suggestions.
- Local fallback analysis is rule-based and is not equivalent to a full compiler, static-analysis suite, or security scanner.
- Language selection does not mean every language construct or framework-specific issue can be detected.
- Gemini availability, model behavior, network connectivity, and API quota can affect AI-assisted results.
- The review score is an application-provided indicator, not a standardized industry metric.

## Future improvements

- Automated unit and integration test coverage.
- More extensive language-specific static analysis.
- Review comparison and exportable reports.
- Improved validation and error reporting for unsupported or malformed input.
- CI workflow for linting and tests before deployment.

## Author

**Yogesh Chauhan**  
B.Tech — Computer Science and Engineering  
GitHub: https://github.com/Yogeshchau279  
LinkedIn: https://www.linkedin.com/in/yogesh-chauhan-636a58383

---

If you find an issue, please include the steps to reproduce it and remove all credentials or personal data before sharing logs.
