[[Home]] · Deployment

# Deployment

The Chess project uses a custom auto-deploy system triggered via a PHP endpoint. The client is a static site served by Apache, and the API server runs under pm2 on Node.js.

## Architecture

```
GitHub (main branch)
    │
    ▼
deploy.php (Apache, /chess/deploy.php)
    │
    ▼
deploy-run.sh (bash, runs as bitnami user via sudo)
    │
    ├── target=client  → git pull chess-client → done
    ├── target=server  → git pull chess-api → npm install → pm2 restart → git pull chess-client
    └── target=both    → same as server
```

### Components

| Component | Location | Repo | Process |
|-----------|----------|------|---------|
| **Chess Client** | `/opt/bitnami/apache/htdocs/chess` | [bh679/chess-client](https://github.com/bh679/chess-client) | Static files served by Apache |
| **Chess API** | `/home/bitnami/server/chess-api` | [bh679/chess-api](https://github.com/bh679/chess-api) | Node.js, managed by pm2 (`chess-api`) |
| **Deploy Endpoint** | `/opt/bitnami/apache/htdocs/chess/deploy.php` | Part of chess-client repo | PHP script called via HTTP |
| **Deploy Runner** | `/home/bitnami/server/deploy-run.sh` | On server only | Bash script, invoked by deploy.php via sudo |
| **Deploy Token** | `/home/bitnami/server/.deploy-token` | Not in any repo | Shared secret for authentication |

## Triggering a Deploy

### Via curl (standard method)

```bash
# Client only
curl -s "https://brennan.games/chess/deploy.php?token=$(cat /home/bitnami/server/.deploy-token)&target=client"

# Server + client
curl -s "https://brennan.games/chess/deploy.php?token=$(cat /home/bitnami/server/.deploy-token)&target=server"

# Both (same as server)
curl -s "https://brennan.games/chess/deploy.php?token=$(cat /home/bitnami/server/.deploy-token)&target=both"
```

### Expected Responses

**Success:**
```json
{"status": "ok", "target": "client", "output": ["Deploying client...", "Client: Already up to date."]}
```

**Blocked (version mismatch):**
```json
{"status": "blocked", "message": "Client deploy blocked — server version too old", "output": ["BLOCKED: needs_server:1.04:1.03"]}
```
HTTP 409 — deploy the server first (`target=server`), which will also pull the client.

**Auth failure:** HTTP 403
**Bad target:** HTTP 400

## Version Compatibility

The deploy system enforces API version compatibility:

1. `chess-client/package.json` declares `requiredApiVersion` (e.g., `"1.03"`)
2. `chess-api/package.json` declares `version` (e.g., `"1.04.0000"`)
3. Before deploying the client, `deploy-run.sh` compares these versions
4. If the server version is lower than the required version, the client deploy is **blocked**

When blocked, deploy the server first:
```bash
curl -s "https://brennan.games/chess/deploy.php?token=$(cat /home/bitnami/server/.deploy-token)&target=server"
```
This updates the server, restarts pm2, and then pulls the client automatically.

## What Each Target Does

### `target=client`
1. Fetch latest from `origin/main`
2. Check version compatibility (client's `requiredApiVersion` vs server's `version`)
3. If compatible: `git pull origin main` in the client directory
4. If incompatible: return HTTP 409 with BLOCKED message

### `target=server` (or `target=both`)
1. `git pull origin main` in the API directory
2. If `package.json` changed: run `npm install`
3. Restart via `pm2 restart chess-api`
4. Then deploy client (same as `target=client`, but skips compat check since server was just updated)

## Process Management

The chess-api server runs under [pm2](https://pm2.keymetrics.io/):

```bash
# Check status
pm2 list

# View logs
pm2 logs chess-api

# Restart manually
pm2 restart chess-api

# Check if running
pm2 show chess-api
```

## Post-Merge Deploy Workflow

After merging a PR to `main` in either repo, the agent should:

1. **Read the deploy token:** `cat /home/bitnami/server/.deploy-token`
2. **Trigger deploy:**
   - Client-only changes: `target=client`
   - Server changes (or both): `target=server`
3. **Verify response:** Check for `"status": "ok"`
4. **Report result** to the user

## Troubleshooting

### Production is on wrong branch
Both repos should be on `main`. If a repo is checked out to a feature branch:
```bash
cd <repo-dir>
git checkout main
git pull origin main
```
Then restart pm2 if it was the API: `pm2 restart chess-api`

### Deploy script fails silently
Check the deploy log:
```bash
cat /home/bitnami/server/deploy.log
```

### pm2 process keeps restarting
Check for crashes:
```bash
pm2 logs chess-api --lines 50
```

### Version mismatch blocking deploy
1. Check required version: `grep requiredApiVersion /opt/bitnami/apache/htdocs/chess/package.json`
2. Check server version: `grep '"version"' /home/bitnami/server/chess-api/package.json`
3. Deploy server first to upgrade: `target=server`

## File Locations Reference

| File | Purpose |
|------|---------|
| `/opt/bitnami/apache/htdocs/chess/deploy.php` | HTTP endpoint, validates token, calls deploy-run.sh |
| `/home/bitnami/server/deploy-run.sh` | Performs git pull, npm install, pm2 restart |
| `/home/bitnami/server/.deploy-token` | Shared secret (not in any repo) |
| `/home/bitnami/server/deploy.log` | Deploy activity log |

## See Also

- [[Workflow-Design]] — full feature lifecycle including shipping and deploy steps
- [[Product-Engineer]] — agent role and deploy responsibilities
