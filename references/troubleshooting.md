# Catalyst Node.js Deployment — Troubleshooting Guide

---

## App Deploys but Won't Respond (502 / Timeout)

**Most common cause: Port not bound to `X_ZOHO_CATALYST_LISTEN_PORT`.**

Check your app:
```javascript
// Wrong — hardcoded port
app.listen(3000)

// Correct
const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0')
```

Also check:
- The `command` in `app-config.json` matches your entry file name
- Test locally: `X_ZOHO_CATALYST_LISTEN_PORT=3000 node app.js`
- Ensure the app binds to `0.0.0.0` (not `localhost` or `127.0.0.1`)

---

## `Cannot find module 'express'` (or any package)

`node_modules` is missing from the deployed build path.

**Fix:**
```bash
cd your-app-directory
npm install           # or: npm ci --only=production
catalyst deploy
```

Ensure `node_modules` is in the **same directory** as your entry file and `package.json`.

---

## `npm ERR!` During App Startup

Wrong startup command or missing npm script.

Check your `package.json`:
```json
{
  "scripts": {
    "start": "node app.js"
  }
}
```

If using `npm start` as the command, the `start` script must exist.

Test locally:
```bash
npm start
```

---

## App Crashes Immediately (502 Right After Deploy)

1. Check logs:
   ```bash
   catalyst logs --app <your-appsail-service-name>
   ```
2. Look for: syntax errors, missing env vars, failed imports
3. Test locally with production-like env:
   ```bash
   NODE_ENV=production X_ZOHO_CATALYST_LISTEN_PORT=3000 node app.js
   ```

---

## NestJS / TypeScript — `dist/` Not Found

You must build before deploying:
```bash
npm run build     # generates dist/
catalyst deploy
```

Verify `dist/main.js` exists before running `catalyst deploy`.

**app-config.json:**
```json
{
  "command": "node dist/main.js"
}
```

---

## Next.js — App Not Starting

Must build before deploy:
```bash
npm run build     # generates .next/
catalyst deploy
```

**package.json start script must use the port env var:**
```json
{
  "scripts": {
    "start": "next start -p $X_ZOHO_CATALYST_LISTEN_PORT"
  }
}
```

**app-config.json:**
```json
{
  "command": "sh -c \"npm run start\""
}
```

---

## `PermissionError` / Cannot Write File

Catalyst restricts writes to the current directory at runtime.

**Fix:** Use `/tmp` for any file writes:
```javascript
const os = require('os')
const path = require('path')
const fs = require('fs')

// Wrong
fs.writeFileSync('output.txt', data)

// Correct
const tmpPath = path.join(os.tmpdir(), 'output.txt')
fs.writeFileSync(tmpPath, data)
```

---

## `catalyst deploy` Fails — "catalyst.json not found"

Run from the root of your Catalyst project (where `catalyst.json` lives):
```bash
cd /path/to/my-catalyst-project
catalyst deploy
```

If `catalyst.json` is missing:
```bash
catalyst init
```

---

## Works in Dev, Fails in Production

**Cause:** Environment variables not set for production environment.

**Fix:**
1. In Catalyst console, switch to **Production** environment
2. Go to **Serverless → AppSail → [your service] → Configurations**
3. Add all required env vars for production
4. Promote again

---

## Zoho API — `Invalid grant token` or 401

- Grant tokens expire in 10 minutes — generate and exchange immediately
- Check you used the correct scopes when generating grant token
- Test token refresh manually:

```bash
curl -X POST https://accounts.zoho.com/oauth/v2/token \
  -d "refresh_token=YOUR_TOKEN" \
  -d "client_id=YOUR_ID" \
  -d "client_secret=YOUR_SECRET" \
  -d "grant_type=refresh_token"
```

---

## Viewing Logs

```bash
# Via CLI
catalyst logs --app <your-appsail-service-name>

# Via Console
# Serverless → AppSail → [service] → Logs
```

---

## Memory / Performance Issues

Increase memory in `app-config.json`:
```json
{ "memory": 512 }
```

Valid values: `256`, `512`, `1024`, `2048` MB. Redeploy after changing.

---

## Cold Start Slowness

AppSail scales to zero when idle. Mitigations:
- Lazy-load heavy modules (require inside functions, not at top level)
- Use Catalyst **Cron** to ping your app endpoint periodically
- Cache frequent Zoho API responses using Catalyst **Cache** component

---

## Force Push / Standalone Deploy

Deploy AppSail alone without prior init:
```bash
cd /path/to/your/node/app
catalyst appsail:deploy \
  --name my-service-name \
  --stack nodejs \
  --command "node app.js"
```

---

## Useful CLI Commands

```bash
catalyst login                    # Authenticate
catalyst init                     # Initialize new project
catalyst appsail:add              # Add AppSail to existing project
catalyst deploy                   # Deploy all resources
catalyst appsail:deploy           # Deploy AppSail only
catalyst deploy --only client     # Deploy client only
catalyst logs --app <name>        # View logs
catalyst serve                    # Serve locally for testing
catalyst pull                     # Pull project from console
catalyst project:list             # List all projects
```
