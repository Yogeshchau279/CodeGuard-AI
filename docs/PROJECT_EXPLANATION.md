# CodeGuard-AI — Project Explanation

## 30-second explanation

CodeGuard-AI is a full-stack AI-assisted code review platform. A user can paste source code or upload a supported code file, choose a programming language, and receive a structured review containing a quality score, possible issues, severity levels, line references, and recommendations. The application uses a React frontend, an Express backend, MongoDB for user and review data, and Google Gemini for AI-assisted analysis, with a local analysis fallback.

## 1-minute interview explanation

I developed CodeGuard-AI to make basic code-review feedback easier to access through a web application. The frontend is built with React and Vite, where users can register, log in, select from 18 language options, paste code, or upload a supported source file. The frontend communicates with a Node.js and Express REST API. The backend handles authentication, review requests, and database operations. MongoDB stores user accounts and review history. For code analysis, the application can use the Google Gemini API and also has a local fallback analyzer. The result is shown with a score, issue details, severity, line references, and suggestions. I deployed the frontend on Vercel and the backend on Render, with MongoDB Atlas as the database.

## Problem being addressed

Developers, especially learners, may overlook common code-quality problems when reviewing code manually. CodeGuard-AI provides an accessible interface for submitting code and receiving organized feedback that can help the developer inspect and improve it.

## Main modules

1. **Authentication:** registration, login, logout, JWT-based protected requests.
2. **Code workspace:** editor, language selection, sample code, and source-file upload.
3. **Review engine:** Gemini-assisted analysis and local fallback.
4. **Results panel:** score, issues, severity, line numbers, and suggestions.
5. **Review history:** retrieves saved reviews for the signed-in user.
6. **Settings and status:** account/session details and service connection indicators.

## Technology choices

- **React + Vite:** component-based frontend and development/build tooling.
- **Node.js + Express:** backend REST API.
- **MongoDB + Mongoose:** persistence for users and review records.
- **Google Gemini API:** AI-generated code-review feedback.
- **JWT + bcryptjs:** token-based authentication and password hashing.
- **Helmet, CORS, express-rate-limit:** backend security-related middleware/configuration.
- **Vercel + Render:** separate frontend and backend deployment.

## What I learned

- Connecting a React frontend to a REST API.
- Handling registration, login, and protected requests.
- Persisting user-specific records in MongoDB.
- Integrating an external generative-AI API.
- Designing a fallback path when an external AI service is unavailable.
- Deploying frontend and backend separately and configuring environment variables and CORS.
- Debugging deployment and database connectivity issues.

## Honest limitations to mention

- AI feedback is not guaranteed to be correct and must be reviewed by a developer.
- The local fallback is rule-based and is not a replacement for a compiler or a comprehensive static-analysis tool.
- Support for a language in the selector does not guarantee detection of every language-specific issue.
- AI results can depend on API availability, quota, and model behavior.
