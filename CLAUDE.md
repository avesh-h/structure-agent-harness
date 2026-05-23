# My Project

A Node.js/Express backend with React frontend.

## Stack

- Backend: Express.js + Mongoose (MongoDB)
- Frontend: React 18 + Vite
- Auth: JWT (access + refresh tokens)
- Runtime: Node.js

## Conventions

- ES modules (import/export), not CommonJS
- Async/await everywhere, no raw .then() chains
- Environment variables via .env files (never hardcode secrets)
- Error responses: { success: false, message: "...", error: "..." }
- Success responses: { success: true, data: {...} }

## Architecture

- `src/controllers/` — HTTP handlers, calls services only
- `src/services/` — Business logic, calls repositories
- `src/repositories/` — Database queries via Mongoose
- `src/models/` — Mongoose schemas
- `src/routes/` — Express route definitions
- `src/middlewares/` — Auth, validation, error handling

## Commands

- `npm run dev` — Start dev server with nodemon
- `npm run build` — Production build
- No tests configured yet

## Navigation Rule

When working on a task, ALWAYS read the CLAUDE.md inside the target
folder before making changes. Each folder's CLAUDE.md has specific
patterns and context for that area.
