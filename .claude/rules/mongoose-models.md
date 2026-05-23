---
globs: "**/models/**/*.js"
---

# Mongoose Model Rules

All Mongoose schemas MUST include:
- `timestamps: true` option
- Appropriate field-level validations (required, enum, minLength etc.)
- `select: false` on sensitive fields (password, tokens, secrets)
- Descriptive field comments where the purpose isn't obvious

Never define virtual fields or methods in the schema file itself.
Put those in a separate utils file if needed.
