# Claude Code Agent Harness — Reference Architecture

A complete reference setup showing how to organize the `.claude/` directory
to get maximum output from the Claude Code agent with minimal hallucination.

---

## 📁 Folder Structure

```
project-root/
│
├── CLAUDE.md                    ← Always loads. Project map & conventions.
├── .mcp.json                   ← External tool connections (databases, APIs).
├── .gitignore                  ← Excludes personal/local config from git.
│
└── .claude/
    ├── settings.json           ← Permissions (deny patterns) + hooks.
    ├── settings.local.json     ← Personal overrides (gitignored, never committed).
    │
    ├── rules/                  ← Path-scoped rules (load only for matching files).
    │   ├── mongoose-models.md      Loads when Claude touches **/models/**/*.js
    │   ├── controllers.md          Loads when Claude touches **/controllers/**/*.js
    │   ├── react-components.md     Loads when Claude touches **/*.jsx or **/*.tsx
    │   └── error-handling.md       Loads when Claude touches error/middleware files
    │
    ├── skills/                 ← On-demand procedures (load when invoked or auto-matched).
    │   ├── new-endpoint/
    │   │   └── SKILL.md            Invoke: /new-endpoint or auto when "add route/API"
    │   ├── deploy/
    │   │   └── SKILL.md            Invoke: /deploy (manual only, model won't auto-trigger)
    │   └── db-migration/
    │       └── SKILL.md            Invoke: /db-migration or auto when "add field/schema"
    │
    ├── agents/                 ← Subagents (delegated workers with own context window).
    │   ├── code-reviewer.md        Read-only agent that reviews code for issues
    │   └── security-auditor.md     Read-only agent that scans for vulnerabilities
    │
    ├── commands/               ← Legacy skill format (still works, same as skills/).
    │   └── quick-commit.md         Invoke: /quick-commit
    │
    └── output-styles/          ← Response formatting presets.
        └── concise.md              Apply with: /output-style concise
```

---

## 🧠 How Each Piece Works

### 1. CLAUDE.md — The Always-On Memory

| Property       | Detail                                      |
| -------------- | ------------------------------------------- |
| **When loads** | Every session, at startup                   |
| **Purpose**    | Project context, conventions, architecture  |
| **Where**      | Project root and/or subdirectories          |
| **Size target**| Under 200 lines per file                    |

Claude reads this first, every time. Keep it lean — facts only.
If something is a multi-step procedure → move it to a skill.
If something only matters for certain file types → move it to a rule.

**Subdirectory CLAUDE.md files** (e.g. `microservices/auth-service/CLAUDE.md`)
are lazy-loaded — they only enter context when Claude touches files in that folder.

---

### 2. rules/ — Path-Scoped Instructions

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | When Claude touches files matching the glob pattern  |
| **Purpose**    | File-type-specific conventions                       |
| **Where**      | `.claude/rules/` at project root                     |
| **Format**     | Markdown with YAML frontmatter containing `globs`    |

Rules are like mini CLAUDE.md files that only load when relevant.

```markdown
---
globs: "**/models/**/*.js"
---

All Mongoose schemas must include timestamps: true.
```

This rule ONLY loads when Claude edits a model file. It doesn't waste
context tokens when Claude is working on a React component.

**When to add a new rule:** Every time Claude makes a pattern mistake
on a specific file type, add a rule for that file type.

---

### 3. skills/ — On-Demand Expertise

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | On-demand (auto-matched by description, or /invoke)  |
| **Purpose**    | Multi-step procedures for specific tasks             |
| **Where**      | `.claude/skills/<name>/SKILL.md`                     |
| **Format**     | Markdown with YAML frontmatter                       |

Skills are the biggest context-saver. A 50-line deployment procedure
in CLAUDE.md wastes tokens in every session. As a skill, those 50 lines
only load when you actually deploy.

**Two ways to trigger a skill:**
1. **Auto** — Claude reads the `description` and loads it when your prompt matches
2. **Manual** — You type `/deploy` to invoke it directly

**Prevent auto-invocation** with `disable-model-invocation: true` in frontmatter.
Use this for destructive operations (deploy, delete, migrate).

**Skills can have supporting files:**
```
skills/
└── deploy/
    ├── SKILL.md              ← Main instructions
    ├── checklist.md          ← Pre-deploy checklist
    └── scripts/
        └── health-check.sh   ← Script Claude can execute
```

---

### 4. agents/ — Subagents (Delegated Workers)

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | When Claude delegates or you ask for a specific agent|
| **Purpose**    | Isolated workers with own context window             |
| **Where**      | `.claude/agents/<name>.md`                           |
| **Format**     | Markdown with YAML frontmatter                       |

Subagents solve the context overflow problem. Instead of the main Claude
reading 50 files to understand something, it spawns a subagent that does
the reading in its own context and returns only the summary.

**Key frontmatter fields:**
- `model` — which model to use (haiku = fast/cheap, sonnet = capable)
- `tools` — restrict what the agent can do (Read, Grep, Glob = read-only)
- `description` — when Claude should auto-delegate to this agent

**Built-in subagents** (always available, no setup needed):
- **Explore** — fast read-only codebase search (uses Haiku)
- **Plan** — research agent for plan mode
- **General-purpose** — full-capability worker

---

### 5. settings.json — Permissions & Hooks

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | Always active                                        |
| **Purpose**    | Control what Claude can access + automated scripts   |
| **Where**      | `.claude/settings.json` (shared) + `settings.local.json` (personal) |

**permissions.deny** — glob patterns for files Claude cannot read or write:
```json
{
  "permissions": {
    "deny": ["**/node_modules/**", "**/.env", "**/build/**"]
  }
}
```

**hooks** — scripts that run at lifecycle events:
- `SessionStart` — runs when a session begins
- `SessionEnd` / `Stop` — runs when Claude finishes
- `PreToolUse` — runs before Claude uses a tool (can block it)
- `PostToolUse` — runs after a tool call succeeds
- `UserPromptSubmit` — runs when you submit a prompt

**settings.local.json** — your personal overrides, automatically gitignored.
Merges with settings.json; your local values win on conflict.

---

### 6. commands/ — Legacy Skill Format

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | When invoked with /command-name                      |
| **Purpose**    | Single-file prompts (same as skills but simpler)     |
| **Where**      | `.claude/commands/<name>.md`                         |

Commands are the older format. They work exactly like skills but are
single files (no folder needed). If a command and a skill share the same
name, the skill wins.

**Use commands for:** Simple, single-file prompts that don't need
supporting files. Use skills for everything else.

---

### 7. output-styles/ — Response Formatting

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | When you activate a style                            |
| **Purpose**    | Change how Claude formats its responses              |
| **Where**      | `.claude/output-styles/<name>.md`                    |

Plain text instructions that modify Claude's output format for the session.

---

### 8. .mcp.json — External Tool Connections

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | Always available once configured                     |
| **Purpose**    | Connect Claude to external services                  |
| **Where**      | Project root `.mcp.json`                             |

MCP (Model Context Protocol) lets Claude access tools it can't normally
reach — databases, ticketing systems, documentation platforms.

---

### 9. Auto Memory — Claude's Own Notes

| Property       | Detail                                              |
| -------------- | --------------------------------------------------- |
| **When loads** | Every session (first 200 lines)                      |
| **Purpose**    | Notes Claude writes to itself based on corrections   |
| **Where**      | `~/.claude/projects/<project>/memory/` (auto-managed)|

You don't manage this directly. Claude learns from your corrections
during sessions and writes notes so it doesn't repeat mistakes.

Trigger with `/memory` command to review and manage.

---

## 🔄 Loading Order (What Loads When)

```
Session starts
│
├─ ALWAYS LOAD:
│  ├── ~/.claude/CLAUDE.md              (personal global preferences)
│  ├── project/CLAUDE.md                (project context)
│  ├── .claude/settings.json            (permissions + hooks)
│  └── Auto memory                      (Claude's notes from past sessions)
│
├─ LOAD ON FILE MATCH:
│  └── .claude/rules/*.md               (when Claude touches matching files)
│
├─ LOAD ON DEMAND:
│  ├── .claude/skills/*/SKILL.md        (when prompt matches or /invoked)
│  ├── Subdirectory CLAUDE.md files     (when Claude touches files there)
│  └── .claude/agents/*.md              (when Claude delegates a task)
│
└─ ALWAYS AVAILABLE (but not loaded into context):
   └── .mcp.json                        (external tool connections)
```

---

## 🎯 Priority — What to Build First

| Priority | What               | Time  | Impact   |
| -------- | ------------------ | ----- | -------- |
| 1        | CLAUDE.md          | 30min | ★★★★★   |
| 2        | settings.json      | 5min  | ★★★★☆   |
| 3        | rules/             | 10min | ★★★★☆   |
| 4        | skills/            | 15min | ★★★☆☆   |
| 5        | agents/            | 15min | ★★★☆☆   |
| 6        | .mcp.json          | later | ★★☆☆☆   |

Build each piece when you feel the pain it solves, not all at once.

---

## 📍 Where Things Live — Root vs Subdirectory

| Thing              | Root level | Subdirectory | Why                                    |
| ------------------ | ---------- | ------------ | -------------------------------------- |
| CLAUDE.md          | ✅          | ✅            | Root = map, subdirectory = local rules |
| .claude/settings   | ✅          | ❌            | One config covers the whole project    |
| .claude/rules/     | ✅          | ❌            | Globs handle path scoping             |
| .claude/skills/    | ✅          | ✅ (rare)     | Skills are task-based, not folder-based|
| .claude/agents/    | ✅          | ❌            | Agents are project-wide capabilities   |
| .claude/commands/  | ✅          | ❌            | Same as skills                         |
| .mcp.json          | ✅          | ❌            | External connections are project-wide  |

---

## 🔗 Useful Links

- [Claude Code Docs — .claude directory](https://code.claude.com/docs/en/claude-directory)
- [Claude Code Docs — Memory](https://code.claude.com/docs/en/memory)
- [Claude Code Docs — Skills](https://code.claude.com/docs/en/skills)
- [Claude Code Docs — Subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Docs — Hooks](https://code.claude.com/docs/en/hooks)
- [Claude Code Docs — Best Practices](https://code.claude.com/docs/en/best-practices)
- [Blog: How Claude Code Works in Large Codebases](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)
