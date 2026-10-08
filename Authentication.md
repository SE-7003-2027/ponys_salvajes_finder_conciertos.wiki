# Authentication & Session Management

## Registration and Login Endpoints
The application handles user authentication securely through dedicated REST endpoints, user credentials are encrypted before database storage.

## JWT and Session Persistence
* **Tokens:** We utilize JSON Web Tokens (JWT) for stateless authentication.
* **Persistence:** Session persistence is maintained by storing the JWT securely to handle authentication. The client attaches this token to the `Authorization` header for all protected API requests, ensuring users remain logged in across page reloads and browser sessions.