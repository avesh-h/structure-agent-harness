---
description: Create a new API endpoint following the layered architecture. Use when user asks to add a route, create an API, add an endpoint, or build a new feature.
---

## Steps to create a new endpoint

Follow this order strictly:

### 1. Model (if new data is needed)
- Create Mongoose schema in `src/models/`
- Include timestamps: true and proper validations
- Add select: false on sensitive fields

### 2. Repository
- Create repository file in `src/repositories/`
- Export as singleton instance
- Only Mongoose queries here — no business logic

### 3. Service
- Create service file in `src/services/`
- Export as singleton instance
- All business logic lives here
- Call repository methods, never touch Mongoose directly

### 4. Controller
- Create controller file in `src/controllers/`
- Parse request → call service → send response
- Wrap in try-catch, use custom error classes

### 5. Route
- Add route in `src/routes/v1/`
- Apply auth middleware on protected routes
- Mount on the Express app

### 6. Verify
- Test manually with Postman or curl
- Check error responses return correct format
