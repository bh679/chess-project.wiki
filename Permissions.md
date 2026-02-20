[[Home]] · Permissions

# Permissions

The Product Engineer agent's permissions are configured via Claude Code's settings files. These control which tools the agent can use autonomously (without prompting the user) and which operations are blocked entirely.

## How Permissions Work

Claude Code has a permission system that gates tool usage. When the agent tries to use a tool:

1. If the tool matches an **allow** rule — it executes without prompting the user
2. If the tool matches a **deny** rule — it is blocked entirely (the agent cannot use it even if the user approves)
3. If neither — the user is prompted to approve or deny the action

Permissions are defined in two files:

| File | Scope | Committed |
|---|---|---|
| `.claude/settings.json` | Shared across all sessions and users | Yes (in git) |
| `.claude/settings.local.json` | Local to this machine only | No (gitignored) |

Both files have the same structure. Local settings extend (not replace) the shared settings.

## Current Configuration

### `.claude/settings.json` (shared)

```json
{
  "permissions": {
    "allow": [
      "Edit",
      "Write",
      "Bash",
      "WebFetch(domain:github.com)",
      "WebFetch(domain:raw.githubusercontent.com)"
    ],
    "deny": [
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Bash(rm -rf *)"
    ]
  }
}
```

### `.claude/settings.local.json` (local only)

```json
{
  "permissions": {
    "allow": [
      "Bash(python3:*)",
      "Bash(gh api:*)"
    ]
  }
}
```

## Allow Rules

### Tool-Level Permissions

| Rule | Effect |
|---|---|
| `Edit` | Agent can edit any existing file without prompting |
| `Write` | Agent can create any new file without prompting |
| `Bash` | Agent can run any shell command without prompting (subject to deny rules) |

These three permissions give the agent broad development autonomy. It can modify code, create files, run builds, execute tests, use git, and interact with the filesystem — all without interrupting the user.

### Domain-Scoped WebFetch

| Rule | Effect |
|---|---|
| `WebFetch(domain:github.com)` | Agent can fetch content from github.com |
| `WebFetch(domain:raw.githubusercontent.com)` | Agent can fetch raw file content from GitHub |

These allow the agent to read GitHub pages, API responses, and raw file content. All other domains require user approval.

### Local-Only Permissions

| Rule | Effect |
|---|---|
| `Bash(python3:*)` | Agent can run Python scripts without prompting |
| `Bash(gh api:*)` | Agent can make GitHub API calls via `gh api` without prompting |

These are in `settings.local.json` (not committed to git) because they are machine-specific. The `gh api` permission is particularly useful for project board management.

## Deny Rules

Deny rules block operations entirely — the agent cannot perform them even if it tries.

| Rule | Blocks | Rationale |
|---|---|---|
| `Bash(git push --force *)` | Force pushing to any remote | Prevents overwriting remote history and losing other people's work |
| `Bash(git reset --hard *)` | Hard resetting to any ref | Prevents losing uncommitted local changes |
| `Bash(rm -rf *)` | Recursive force deletion | Prevents accidental deletion of directories |

These three rules protect against the most common destructive git and filesystem operations. The agent can still:
- `git push` (regular push, no force)
- `git reset` (soft reset, without `--hard`)
- `rm` (delete individual files, without `-rf`)

## Permission Rule Syntax

Rules use a pattern matching system:

| Pattern | Matches |
|---|---|
| `Bash` | Any bash command |
| `Bash(git push --force *)` | Bash commands starting with `git push --force` followed by anything |
| `WebFetch(domain:github.com)` | WebFetch calls to github.com only |
| `Bash(python3:*)` | Bash commands starting with `python3` |
| `Bash(gh api:*)` | Bash commands starting with `gh api` |

The `*` wildcard matches any remaining text. Rules are matched in order: deny rules take precedence over allow rules.

## Design Rationale

The permission configuration follows a principle of **broad autonomy with hard safety limits**:

- **Allow everything the agent needs for normal development** — editing files, running commands, fetching from GitHub. The agent should not need to interrupt the user for routine operations.
- **Block operations that could lose work or cause irreversible damage** — force pushing, hard resets, recursive deletion. These are never needed during normal development and the risk of accidental use is high.
- **Prompt for everything else** — the user decides on a case-by-case basis for unfamiliar operations.

This means a typical feature session (edit code, run tests, create branches, push, create PRs) runs entirely without user prompts for permissions. The only user interactions are at the workflow gates: plan approval and merge confirmation.

## Modifying Permissions

**To add a shared permission** (applies to all machines):
Edit `.claude/settings.json` and commit the change.

**To add a local-only permission** (this machine only):
Edit `.claude/settings.local.json` (gitignored, not shared).

**To block a new operation:**
Add it to the `deny` list in `.claude/settings.json`.

## See Also

- [[Product-Engineer]] — agent role, responsibilities, and configuration
- [[Workflow-Design]] — detailed workflow stages and mechanisms
