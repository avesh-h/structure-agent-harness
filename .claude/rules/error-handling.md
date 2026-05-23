---
globs: "**/middlewares/**/*.js,**/errors/**/*.js,**/utils/errors/**/*.js"
---

# Error Handling Rules

Use the custom error hierarchy:
- AppError (base) — never throw directly
- ClientError (4xx) — bad user input, missing fields, unauthorized
- ServiceError (5xx) — internal failures, third-party API failures
- ValidationError (400) — wraps Mongoose validation errors

Always throw custom error classes from the service layer.
Never do `res.status().json()` directly from services — let the
global error middleware handle formatting.

Error response format: { name, message, explanation }
