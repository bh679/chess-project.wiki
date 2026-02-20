[[Home]] · Product Engineer

# Product Engineer

The **Product Engineer** is a Claude Code agent that owns a single feature end-to-end within a dedicated session. It plans, builds, tests, ships, and documents each feature — the user's role is to describe the feature, approve the plan, and confirm the merge.

## Role

The Product Engineer is defined in `CLAUDE.md` at the chess-project root. When a Claude Code Desktop session is opened from the project directory, the agent loads these instructions and operates as a full-stack developer with project management responsibilities.

**What the agent does:**
- Creates and manages project board items (status, priority, estimation, categories)
- Enters plan mode to design implementations before writing any code
- Creates git worktrees for isolated concurrent development
- Implements features following repo-specific coding standards
- Starts local dev servers and runs automated tests
- Takes Playwright screenshots and analyses them visually
- Creates PRs and merges them (with user confirmation)
- Documents features in the appropriate wiki
- Cleans up worktrees and ports when done

**What the agent never does:**
- Implement before the user approves the plan
- Merge a PR without explicit user confirmation
- Manually set the Score field (auto-calculated)
- Mix multiple features in a single session

## Session Model

Each Claude Code Desktop session handles exactly **one feature**. Sessions have three identifiers:

| Identifier | Mutable | Purpose |
|---|---|---|
| **Session ID** (UUID) | No | CLI resume: `claude --resume <id>` |
| **Slug** | No | Internal reference |
| **Title** | Yes | Shown in Desktop sidebar, renamed to `Feature: <Name>` |

At the start of every session, the agent discovers its session ID by finding the most recently created JSONL file in `~/.claude/projects/` for the project path. This ID is stored in memory and included in the project board item description so the session can be resumed later.

## Data Sources

The agent has access to three repositories, three wikis, and a GitHub Project board:

### Repositories

| Repo | Path | Purpose |
|---|---|---|
| chess-project | `./` | Agent config, permissions, test setup |
| chess-client | `./chess-client/` | Static HTML/CSS/JS chess game |
| chess-api | `./chess-api/` | Express.js API with SQLite |

### Wikis

| Wiki | Path | Covers |
|---|---|---|
| chess-project wiki | `./chess-project-wiki/` | Product Engineer docs, workflow design |
| Chess wiki | `./Wiki/` | Client features, roadmap, scoring |
| chess-api wiki | `./chess-api-wiki/` | Server features, API design, database |

### Project Board

GitHub Project V2 (project number `1`, owner `bh679`). The agent uses `gh` CLI for all project board operations — creating items, updating fields, and triggering score recalculation.

Key fields: Status, Priority, Approved, Categories, Time Estimate, Complexity, Dependencies, Score.

## Coding Standards

Each repository has its own `CLAUDE.md` with coding standards that the agent reads before implementing changes:

- **chess-client** — Vanilla JS, no frameworks, no build step, local-first persistence, `document.querySelector` style
- **chess-api** — CommonJS `require()`, synchronous `better-sqlite3`, idempotent move recording, camelCase API responses
- **chess-project** — Agent configuration only (no application code)

## Configuration Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Full agent instructions (workflow, rules, checklists) |
| `.claude/settings.json` | Permission allow/deny rules (shared, committed) |
| `.claude/settings.local.json` | Local-only permission overrides (gitignored) |
| `playwright.config.js` | Playwright test configuration |
| `package.json` | Playwright dependency |

## Rules

1. **Never implement before plan approval** — use plan mode, wait for the Approve button
2. **Never merge without user confirmation** in the session chat
3. **Never manually set Score** — auto-calculated by `update-scores.yml`
4. **Always trigger score recalculation** after changing project board fields
5. **Check for existing project board items** before creating new ones (avoid duplicates)
6. **Read the repo's CLAUDE.md** before implementing changes
7. **Read the wiki's CLAUDE.md** before writing documentation
8. **One feature per session** — don't mix features
9. **Clean up worktrees and ports** when a feature is done
10. When in doubt, ask the user

## See Also

- [[Workflow-Design]] — detailed workflow stages and mechanisms
- [[Permissions]] — agent permission configuration
