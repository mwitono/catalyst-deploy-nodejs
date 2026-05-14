---
name: catalyst-deploy-nodejs
description: >
  Deploy Node.js web applications (Express, Fastify, Hapi, Koa, Restify, NestJS, or any Node.js
  framework) to Zoho Catalyst AppSail. Use this skill whenever the user wants to deploy, publish,
  host, or push a Node.js app to Catalyst — including first-time deployments, redeployments,
  production pushes, or troubleshooting failed deploys. Also triggers when the user asks about
  "Catalyst AppSail Node.js", "hosting a Node.js app on Catalyst", "deploying Express/NestJS to
  Catalyst", "deploy JavaScript app to Catalyst", or "how do I get my Node app live on Catalyst".
  Always use this skill — do NOT attempt a Catalyst Node.js deployment without it.
---

# Catalyst Deploy — Node.js

A complete deployment guide for Node.js web apps on Zoho Catalyst AppSail.

## Quick Decision

| Situation | Path |
|---|---|
| New app, first deploy | → [Full Deploy Flow](#full-deploy-flow) |
| App already initialized, code changed | → [Redeploy](#redeploy) |
| Deploying to production | → [Promote to Production](#promote-to-production) |
| Deploy failing or app not starting | → [Troubleshooting](#troubleshooting) |
| Zoho Books / CRM integration needed | → [references/zoho-integration.md](references/zoho-integration.md) |
| Framework-specific startup commands | → [references/frameworks.md](references/frameworks.md) |

---

## Supported Runtimes

Catalyst AppSail natively supports these Node.js versions:

| Version | Status |
|---|---|
| Node.js 20 | ✅ Latest stable — recommended |
| Node.js 18 | ✅ Supported |
| Node.js 16 | ✅ Supported |
| Node.js 14 | ⚠️ Deprecated — upgrade recommended |
| Node.js 12 | ⚠️ Deprecated — upgrade recommended |

For Serverless Functions (FaaS), supported runtimes: Node 14, 16, 18, 20.

---

## Prerequisites Checklist

Before starting, confirm all of these:

- [ ] **Node.js** installed locally — `node -v`
- [ ] **npm** or **yarn** available — `npm -v`
- [ ] **Catalyst CLI** installed — `npm install -g zcatalyst-cli`
- [ ] **Zoho account** with Catalyst access at [catalyst.zoho.com](https://catalyst.zoho.com)
- [ ] App runs locally without errors — `node app.js` or `npm start`
- [ ] App binds to port via `X_ZOHO_CATALYST_LISTEN_PORT` env var (see [Port Binding](#critical-port-binding))
- [ ] `node_modules` is present in build directory OR `package.json` lists all dependencies

---

## CRITICAL: Port Binding

**This is the #1 cause of failed deployments.** Your app MUST listen on the port Catalyst provides.

### Express
```javascript
const express = require('express')
const app = express()

app.get('/', (req, res) => res.json({ status: 'ok' }))

const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0', () => {
  console.log(`Server running on port ${port}`)
})
```

### Fastify
```javascript
const fastify = require('fastify')({ logger: true })

fastify.get('/', async () => ({ status: 'ok' }))

const start = async () => {
  const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
  await fastify.listen({ port, host: '0.0.0.0' })
}
start()
```

### Hapi
```javascript
const Hapi = require('@hapi/hapi')

const init = async () => {
  const server = Hapi.server({
    port: process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000,
    host: '0.0.0.0'
  })
  server.route({ method: 'GET', path: '/', handler: () => ({ status: 'ok' }) })
  await server.start()
}
init()
```

### Koa
```javascript
const Koa = require('koa')
const app = new Koa()

app.use(ctx => { ctx.body = { status: 'ok' } })

const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0')
```

> **Note:** Catalyst does not allow modifying the assigned port. Always read from
> `process.env.X_ZOHO_CATALYST_LISTEN_PORT`.

---

## Full Deploy Flow

### Step 1 — Login to Catalyst
```bash
catalyst login
```
Follow the browser prompt to authenticate with your Zoho account.

### Step 2 — Initialize Project
```bash
mkdir my-node-app && cd my-node-app
catalyst init
```

CLI prompts:
- **Select project**: Choose your existing Catalyst project (or create one at console.catalyst.zoho.com)
- **Select features**: Choose `AppSail`
- **Runtime type**: `Catalyst-Managed Runtime`
- **Runtime**: `Node.js` → select version (recommend Node 20)
- **Build path**: your app directory (e.g. `.` or `./src`)

### Step 3 — Configure app-config.json

Catalyst creates `app-config.json` in your app directory. Edit it:

```json
{
  "name": "my-node-app",
  "stack": "nodejs",
  "command": "node app.js",
  "port": null,
  "memory": 256,
  "env_variables": {
    "NODE_ENV": "production",
    "ZOHO_ORG_ID": "your_org_id_here"
  }
}
```

**Startup command examples by framework:**

| Framework | `command` value |
|---|---|
| Express (direct) | `node app.js` |
| Express (npm) | `npm start` |
| Fastify | `node server.js` |
| Hapi | `node index.js` |
| Koa | `node app.js` |
| Restify | `node server.js` |
| NestJS | `node dist/main.js` |
| Next.js | `npm run start` |

> **Shell variable note:** If startup command uses `$VAR`, prefix with shell:
> `sh -c "node app.js --port $X_ZOHO_CATALYST_LISTEN_PORT"`

### Step 4 — Ensure Build Directory is Complete

Before deploying, verify your build directory contains:

- [ ] Main JS file (e.g. `app.js`, `index.js`, `server.js`)
- [ ] `package.json` with all dependencies listed
- [ ] `node_modules/` folder (or Catalyst will install from `package.json`)
- [ ] Any config files (`.env` is NOT needed — use `env_variables` in `app-config.json`)
- [ ] Built files if using TypeScript/NestJS (e.g. `dist/` folder)

> **File write restriction:** Catalyst restricts writes to the current directory at runtime.
> Write temp files to `/tmp` instead.

### Step 5 — Deploy
```bash
# Deploy everything
catalyst deploy

# Or deploy AppSail only
catalyst appsail:deploy
```

After deploy, the CLI prints your app's **endpoint URL**.

### Step 6 — Verify
```bash
curl https://your-app-name-<hash>.zohoappsail.com/
```

---

## Redeploy

For subsequent code changes:

```bash
cd my-node-app
catalyst deploy

# AppSail only (faster)
catalyst appsail:deploy
```

---

## Promote to Production

CLI deploys go to **development environment** only. To go live:

1. Open [console.catalyst.zoho.com](https://console.catalyst.zoho.com)
2. Navigate to your project
3. Click **Deploy to Production**
4. Confirm the promotion

> Production restricts creating new functions/tables/configs. All changes must be done in
> development first, then promoted.

---

## Environment Variables

### In app-config.json (before deploy)
```json
{
  "env_variables": {
    "NODE_ENV": "production",
    "ZOHO_CLIENT_ID": "your-client-id",
    "ZOHO_REFRESH_TOKEN": "your-refresh-token",
    "ZOHO_BOOKS_ORG_ID": "your-org-id"
  }
}
```

### In the Console (after deploy)
Go to: **Serverless → AppSail → [your service] → Configurations → Environment Variables**

### Access in Node.js code
```javascript
const orgId = process.env.ZOHO_BOOKS_ORG_ID
const token = process.env.ZOHO_REFRESH_TOKEN
const nodeEnv = process.env.NODE_ENV || 'development'
```

> Variables are environment-specific — set different values for development and production.

---

## package.json

Always include a `package.json` with a `start` script:

```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "axios": "^1.6.0"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

> **Always specify `engines.node`** — this tells Catalyst which Node version to use.

---

## node_modules

Catalyst automatically bundles files from your build path during deploy.

**Option A — Include node_modules (recommended for reliability):**
```bash
npm install --production   # install only production deps
catalyst deploy
```

**Option B — Let Catalyst install from package.json:**
Catalyst will run `npm install` on the server if `node_modules` is absent but `package.json` exists.

---

## Troubleshooting

Read [references/troubleshooting.md](references/troubleshooting.md) for detailed solutions.

**Quick fixes:**

| Symptom | Likely cause | Fix |
|---|---|---|
| App deploys but won't respond | Port not bound to `X_ZOHO_CATALYST_LISTEN_PORT` | Fix port binding — see [Port Binding](#critical-port-binding) |
| `Cannot find module 'express'` | `node_modules` missing in build path | Run `npm install` then redeploy |
| `npm ERR!` during startup | Wrong startup command or missing script | Check `package.json` `scripts.start` |
| 502 Bad Gateway immediately | App crashes on startup | Check logs: `catalyst logs --app <name>` |
| `catalyst deploy` fails | `catalyst.json` missing | Run `catalyst init` from project root |
| Works in dev, fails in prod | Env vars not set for production | Set env vars in console for production |
| TypeScript/NestJS not found | `dist/` folder not built before deploy | Run `npm run build` before `catalyst deploy` |

---

## Deploy via Console (No CLI)

1. Go to **console.catalyst.zoho.com → Serverless → AppSail**
2. Click **Deploy from Console**
3. Select **Catalyst-Managed Runtime** → **Node.js** → choose version
4. Enter a service name and startup command
5. Upload a ZIP of your build directory (exclude `app-config.json`)
6. Configure environment variables
7. Click **Deploy**

---

## Further Reading

- [references/frameworks.md](references/frameworks.md) — Express, Fastify, Hapi, Koa, NestJS, Next.js examples
- [references/zoho-integration.md](references/zoho-integration.md) — Zoho Books/CRM/Desk from Node.js
- [references/troubleshooting.md](references/troubleshooting.md) — Detailed error solutions

---

*Based on Zoho Catalyst AppSail documentation — last synced May 2026*
