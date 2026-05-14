# catalyst-deploy-nodejs

A Cowork skill for deploying Node.js web applications to Zoho Catalyst AppSail.

## What this skill does

Guides you through the complete process of deploying any Node.js web app (Express, Fastify, Hapi,
Koa, Restify, NestJS, Next.js, or any custom framework) to Zoho Catalyst AppSail — including:

- First-time deployments and redeployments
- Port binding configuration (the #1 cause of failed deploys)
- Environment variable management for dev and production
- Promoting from development to production
- Integrating with Zoho Books, CRM, and Desk via REST API or Catalyst Connections
- Troubleshooting common deployment errors

## Skill Structure

```
catalyst-deploy-nodejs/
├── SKILL.md                        # Main skill — workflows, checklist, quick reference
└── references/
    ├── frameworks.md               # Framework-specific code examples and startup commands
    ├── zoho-integration.md         # Zoho Books/CRM/Desk API integration guide (Node.js)
    └── troubleshooting.md          # Error solutions and debug tips
```

## Trigger phrases

This skill triggers when you say things like:

- "Deploy my Node.js app to Catalyst"
- "How do I host an Express app on Catalyst AppSail?"
- "Deploy NestJS to Zoho Catalyst"
- "My Catalyst Node.js deployment is failing"
- "Set up Zoho Books integration in my Node.js Catalyst app"
- "Deploy JavaScript app to Catalyst"

## Supported Runtimes

| Node.js Version | Status |
|---|---|
| Node 20 | ✅ Recommended |
| Node 18 | ✅ Supported |
| Node 16 | ✅ Supported |
| Node 14 | ⚠️ Deprecated |
| Node 12 | ⚠️ Deprecated |

## Supported Frameworks

| Framework | Startup command |
|---|---|
| Express | `node app.js` |
| Fastify | `node server.js` |
| Hapi | `node index.js` |
| Koa | `node app.js` |
| Restify | `node server.js` |
| NestJS | `node dist/main.js` (build first) |
| Next.js | `npm run start` (build first) |

## Critical Note

All Node.js apps on Catalyst AppSail **must** bind to the port provided by
`X_ZOHO_CATALYST_LISTEN_PORT`. Hardcoded ports will cause the app to fail.

```javascript
const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0')
```

## Based on

- [Zoho Catalyst AppSail Documentation](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/)
- [Zoho Books API v3](https://www.zoho.com/books/api/v3/)
- Last synced: May 2026
