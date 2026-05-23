---
description: Handle database schema changes and migrations. Use when user needs to add fields, change schema, rename collections, or migrate data.
---

## Database Migration Steps

Since this project uses Mongoose (schemaless MongoDB), migrations are
handled through code changes, not SQL migration files.

### Adding a new field to an existing schema

1. Update the Mongoose model in `src/models/`
2. Add a default value if the field should have one for existing documents
3. If the field is required, write a one-time script to backfill existing documents
4. Update any DTOs/validation that reference this model
5. Update the repository layer if new queries are needed
6. Update the service layer for new business logic

### Renaming a field

1. Add the new field to the schema
2. Write a migration script to copy old field → new field
3. Update all code references (repository, service, controller)
4. Remove the old field from the schema
5. Run the migration script against the database

### Important

- Always test migrations against a copy of production data first
- Never run destructive migrations without a backup
- Keep migration scripts in `src/scripts/migrations/` for reference
