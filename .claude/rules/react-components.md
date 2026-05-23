---
globs: "**/*.jsx,**/*.tsx"
---

# React Component Rules

- Functional components only, no class components
- One component per file, filename matches component name (PascalCase)
- Props destructured in function signature
- All API calls go through services/ files, never directly in components
- Use custom hooks for shared stateful logic
- Event handler names: handle + Event (e.g., handleSubmit, handleClick)
