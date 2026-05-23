---
globs: "**/controllers/**/*.js"
---

# Controller Rules

Controllers MUST:
- Only parse the request and call the service layer
- Never contain business logic (no if/else for domain decisions)
- Never call repositories directly — always go through services
- Always wrap async handlers in try-catch
- Send response using the standard format:
  - Success: { success: true, data: {...} }
  - Error: { success: false, message: "...", error: "..." }

Controllers must NOT:
- Import Mongoose models directly
- Make database queries
- Call external APIs (that belongs in services)
