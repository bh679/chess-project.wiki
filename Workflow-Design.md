[[Home]] · Workflow Design

# Workflow Design

The Product Engineer workflow is a single-agent, session-per-feature process. Each feature moves through a defined lifecycle from idea to shipped, with the agent handling implementation and the user providing approvals at key gates.

## Lifecycle

```
Idea → Planned → In Development → Ready for Testing → Testing → Done
```

| Status | What happens | Who acts |
|---|---|---|
| **Idea** | Feature captured on the project board. Agent explores the codebase, estimates effort, sets priority and categories. | Agent |
| **Planned** | Agent enters plan mode, designs the implementation, writes a plan file. Exits plan mode to present the plan for approval. | User reviews |
| **In Development** | User clicks Approve. Agent creates worktree, starts dev server, implements the feature. | Agent |
| **Ready for Testing** | Agent has tested with API calls and Playwright screenshots. Results posted in the session chat and on the project board. | User tests |
| **Testing** | User is actively testing the feature via the local dev URL. | User |
| **Done** | PR merged, feature documented in the wiki, worktree and port cleaned up. | Agent cleanup |

## Stage Details

### 1. Intake

When the user describes a feature:

1. **Check for duplicates** on the project board
2. **Create a project board item** with title, description, session info, and resume command
3. **Set fields:** Status (Idea), Priority, Categories
4. **Estimate:** Time Estimate, Complexity, Dependencies
5. **Trigger score recalculation** via `gh workflow run update-scores.yml --repo bh679/chess-client`

The project board item description always includes:
```
Session: Feature: <Feature Name>
Resume: claude --resume <session-id>
```

### 2. Planning (Plan Mode)

The agent enters plan mode using `/plan` or `EnterPlanMode`. In plan mode:

- The agent can **only read and explore** — no file edits, no code changes
- The agent explores the codebase, reads relevant files, checks wikis
- The agent designs the implementation approach and writes a plan file
- The agent calls `ExitPlanMode` to present the plan

The user sees an **Approve / Reject** button in the Desktop UI. The agent does not proceed until Approve is clicked. Status moves to **Planned** while awaiting approval.

### 3. Implementation

After approval:

1. **Create a git worktree** in `./worktrees/<feature-slug>/` for each repo being changed
2. **Claim a port** in `./ports/<session-id>.json` (lowest available from 3001+)
3. **Start the dev server:** `CLIENT_DIR=./worktrees/<feature-slug>/chess-client PORT=<port> node ./worktrees/<feature-slug>/chess-api/index.js &`
4. **Read the repo's CLAUDE.md** for coding standards
5. **Implement the feature** in the worktree, following established patterns

Status moves to **In Development**.

### 4. Testing

The agent tests its own work before presenting to the user:

**API Testing:**
```bash
curl -X GET http://localhost:<port>/api/<endpoint>
curl -X POST http://localhost:<port>/api/<endpoint> -H "Content-Type: application/json" -d '{"key": "value"}'
```

**Playwright Browser Testing:**
- Launch headless Chromium
- Navigate to `http://localhost:<port>`
- Interact with the UI (click, fill, assert)
- Take screenshots at each step
- Analyse screenshots with vision capabilities (layout, styling, functionality)

**Results:**
- All test output and screenshots posted in the session chat
- Project board item updated with test summary
- Local URL provided for manual testing
- Status moves to **Ready for Testing**

### 5. Shipping

When the user is satisfied:

1. **Create a PR:** `gh pr create --repo bh679/chess-client --title "<name>" --body "<summary>"`
2. **Post PR link** in the session chat
3. **Wait for user confirmation** — never merge without explicit approval
4. **Merge:** `gh pr merge <number> --repo bh679/chess-client --squash`
5. For cross-repo features, repeat for chess-api

### 6. Documentation

After merge:

1. Read the wiki's `CLAUDE.md` for templates and conventions
2. Add entry to the wiki's `Features.md` index
3. Create a `Feature: <Name>.md` page using the documentation template
4. Commit and push wiki changes

Client features go to the Chess Wiki (`./Wiki/`). Server features go to the chess-api Wiki (`./chess-api-wiki/`). Cross-repo features get pages in both.

### 7. Cleanup

1. Remove worktree: `git worktree remove ../worktrees/<feature-slug>/chess-client`
2. Delete branch: `git branch -d dev/<feature-slug>`
3. Stop dev server (by PID)
4. Release port: `rm ./ports/<session-id>.json`
5. Status moves to **Done**
6. Trigger final score recalculation

## Git Worktrees

Worktrees provide isolated working directories for concurrent development. Each session creates worktrees in the sub-repos (chess-client, chess-api) — never in chess-project itself.

**Creating a worktree:**
```bash
cd ./chess-client
git branch dev/<feature-slug>
git worktree add ../worktrees/<feature-slug>/chess-client dev/<feature-slug>
```

This means multiple agent sessions can work on different features simultaneously without interfering with each other. Each worktree has its own branch, its own file state, and its own dev server port.

## Port Management

Ports are tracked in `./ports/` at the chess-project root (shared across all sessions).

**Claiming a port:**
1. Check existing port files in `./ports/`
2. Check what's actually in use: `lsof -i :3001-3099`
3. Pick the lowest available port (starting from 3001)
4. Write claim: `echo '{"port": <port>}' > ./ports/<session-id>.json`

**Releasing a port:**
1. Stop the dev server
2. Remove port file: `rm ./ports/<session-id>.json`

## Project Board Automation

The agent fully manages the project board — the user never needs to touch it.

**Score calculation** is handled by the `update-scores.yml` GitHub Action. The formula:
```
Score = (Priority x 2) + Time Estimate + Complexity + Status Bonus + Dependency Bonus
```

The agent triggers recalculation after any field change. See [[Scoring|https://github.com/bh679/chess-client/wiki/Scoring]] in the Chess wiki for the full formula.

## Operation Checklists

### New Feature (Intake to Plan)
- [ ] Discover session ID and rename session title
- [ ] Check project board for existing duplicate items
- [ ] Create project board item with session info in description
- [ ] Set Status: Idea, Priority, Categories
- [ ] Initial estimation (Time Estimate, Complexity, Dependencies)
- [ ] Trigger score recalculation
- [ ] Enter plan mode, explore codebase, write plan
- [ ] Exit plan mode — user clicks Approve
- [ ] Project board Status to In Development
- [ ] Estimation refined based on detailed plan
- [ ] Trigger score recalculation

### Implementation Start
- [ ] Worktree created for each repo being changed
- [ ] Port claimed in `./ports/<session-id>.json`
- [ ] Dev server running
- [ ] Repo CLAUDE.md read for coding standards

### Testing Complete
- [ ] API tests pass (if API changes were made)
- [ ] Playwright screenshots taken and analysed (if UI changes were made)
- [ ] Test results posted in session chat
- [ ] Project board item updated with test summary and screenshots
- [ ] Project board Status to Ready for Testing

### Feature Shipped
- [ ] PR created and user confirmed merge
- [ ] PR merged
- [ ] Feature documented in appropriate wiki(s)
- [ ] Wiki changes committed and pushed
- [ ] Worktree removed, branch deleted
- [ ] Port released
- [ ] Dev server stopped
- [ ] Project board Status to Done
- [ ] Trigger score recalculation

## See Also

- [[Product-Engineer]] — agent role, responsibilities, and configuration
- [[Permissions]] — agent permission configuration
