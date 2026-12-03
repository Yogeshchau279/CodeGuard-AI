# CodeGuard-AI — Interview Questions and Suggested Answers

Use these as practice answers. Keep them in your own words and only claim details you understand and can demonstrate.

## Project fundamentals

### 1. What is CodeGuard-AI?
CodeGuard-AI is a full-stack web application that accepts source code and provides code-review feedback such as a score, possible issues, severity, line references, and recommendations. It uses Gemini for AI-assisted analysis and includes a local fallback analyzer.

### 2. What problem does it solve?
It gives developers and learners an accessible way to inspect code and receive organized feedback. It can help them notice possible quality issues and areas for improvement.

### 3. What are its main features?
User authentication, an editor, language selection, source-file upload, AI-assisted/local analysis, severity-based findings, line navigation, recommendations, and saved review history.

### 4. Which technologies did you use?
React and Vite for the frontend; Node.js and Express for the backend; MongoDB Atlas and Mongoose for data storage; Google Gemini API for AI-assisted review; JWT and bcryptjs for authentication; and Vercel and Render for deployment.

### 5. Why did you use React?
React lets the interface be divided into reusable components and keeps the UI synchronized with application state. It was suitable for building the editor, authentication screens, review results, and history views.

### 6. Why did you use Node.js and Express?
They provide a JavaScript-based backend for creating REST endpoints, handling authentication, coordinating review requests, and communicating with MongoDB and Gemini.

### 7. Why MongoDB?
The application stores user and review data as documents. MongoDB works naturally with JavaScript objects, while Mongoose provides schemas and models for interacting with the database.

## AI and code review

### 8. How does the AI review work?
The frontend sends the selected language and source code to the backend. The backend runs the review flow and can use the configured Gemini API to generate structured feedback. The result is returned to the frontend and saved in the user's review history.

### 9. Why did you add a local fallback?
An external AI service may be unavailable, unconfigured, or affected by quota and network problems. A local fallback allows the application to provide basic rule-based feedback in those situations. It is not equivalent to Gemini or a full static-analysis tool.

### 10. Is Gemini always used?
No. Gemini is used when it is configured and available. The application also has a local analysis fallback. The result identifies its source as AI or local.

### 11. What does the review score mean?
It is an application-generated code-quality indicator based on the review findings. It is not a universal industry standard and should not be treated as a guarantee of code correctness.

### 12. Does the tool find every bug?
No. It can identify some common issues and provide suggestions, but it cannot guarantee detection of every bug, vulnerability, performance problem, or language-specific issue. Developers should verify its feedback and use tests and other analysis tools.

### 13. How does line navigation work?
Each finding includes a line reference. The frontend uses that line number to move the code editor's scroll position to the corresponding line so the user can inspect it.

### 14. How does file upload work?
The frontend accepts supported source-code file extensions, checks the file size (maximum 5 MB), reads the file as text, and maps its extension to a language before starting the review.

## Backend and database

### 15. How does authentication work?
The user submits registration or login details to the backend. Passwords are hashed/verified using bcryptjs. After successful authentication, the backend returns a JWT. The frontend sends that token in the Authorization header when calling protected endpoints.

### 16. What is JWT?
JSON Web Token is a compact token format used to represent authenticated claims. In this application, the client sends the token with protected requests and the backend verifies it before providing access.

### 17. What is password hashing and why is it needed?
Hashing transforms a password into a one-way representation. The application uses bcryptjs so it does not need to store users' original plain-text passwords.

### 18. How is review history stored?
The backend stores review records in MongoDB and retrieves them through the authenticated reviews endpoint. The UI displays the saved reviews for the signed-in account.

### 19. What is an API?
An API is an interface that lets different parts of a system communicate. Here, the React client sends HTTP requests to Express endpoints and receives JSON responses.

### 20. What is CORS?
Cross-Origin Resource Sharing is a browser security mechanism that controls which origins can access a server. Because the frontend and backend are deployed on different domains, the backend must allow the deployed frontend origin.

## Deployment and security

### 21. Where is the project deployed?
The React frontend is deployed on Vercel, the Express backend is deployed on Render, and MongoDB Atlas hosts the database.

### 22. What is an environment variable?
It is configuration provided to an application at runtime rather than hard-coded in source files. This project uses environment variables for the database URI, JWT secret, Gemini API key/model, CORS origin, and frontend API URL.

### 23. Why should API keys not be committed to GitHub?
A public key or database credential can be copied and misused. Secrets should be stored in local environment files excluded by `.gitignore` and in the hosting provider's environment settings.

### 24. What do Helmet and rate limiting do?
Helmet adds security-related HTTP headers. Rate limiting restricts how frequently a client can call configured endpoints, helping reduce abuse. They are useful protections but do not make an application automatically secure.

### 25. What deployment issue did you resolve?
The deployed frontend and backend use different origins. I updated the backend's CORS origin to the deployed Vercel frontend URL and redeployed the Render service. I also configured the frontend API URL to use the deployed backend.

## Reflection and future scope

### 26. What was challenging?
Connecting the frontend, backend, database, and external AI service required careful configuration. Deployment also required correct environment variables and CORS settings across separate hosting platforms.

### 27. What would you improve next?
I would add automated tests, expand language-specific analysis, improve validation and error handling, add review comparison/export, and strengthen monitoring and deployment automation.

### 28. What did you personally learn?
I learned how a full-stack application connects its UI, REST API, authentication, database, and external AI service, and how to deploy those parts separately.

## Quick revision: request flow

`Browser → React frontend → Express API → Gemini/local analyzer → MongoDB save → JSON response → Results UI`

## Resume-ready project bullets

- Built CodeGuard-AI, a full-stack code-review platform using React, Node.js, Express, MongoDB, and Google Gemini API.
- Implemented authentication, source-code submission and upload, structured review results, and user-specific review history.
- Added AI-assisted analysis with a local fallback, severity-based findings, line references, and actionable suggestions.
- Deployed the frontend on Vercel and backend on Render, with MongoDB Atlas for persistence.
