# Framework-Specific Guide for Catalyst AppSail (Node.js)

All Node.js frameworks are supported — AppSail has no framework restrictions.

---

## Express

**Startup command:** `node app.js` or `npm start`

```javascript
const express = require('express')
const app = express()

app.use(express.json())

app.get('/', (req, res) => {
  res.json({ status: 'ok', framework: 'express' })
})

app.get('/health', (req, res) => res.json({ alive: true }))

const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0', () => {
  console.log(`Express server running on port ${port}`)
})
```

**package.json:**
```json
{
  "scripts": { "start": "node app.js" },
  "dependencies": { "express": "^4.18.2" }
}
```

**With nodemon (dev only — not needed for Catalyst):**
```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "devDependencies": { "nodemon": "^3.0.0" }
}
```

---

## Express + npm start (startup via package.json scripts)

**Startup command:** `npm start`

This is useful when you need pre-start steps (e.g. env setup):

```json
{
  "scripts": {
    "start": "node -r dotenv/config app.js"
  }
}
```

> **Note:** For Catalyst, don't use dotenv in production — use `env_variables` in `app-config.json` instead.

---

## Fastify

**Startup command:** `node server.js`

```javascript
const fastify = require('fastify')({ logger: true })

fastify.get('/', async (request, reply) => {
  return { status: 'ok', framework: 'fastify' }
})

fastify.get('/health', async () => ({ alive: true }))

const start = async () => {
  try {
    const port = parseInt(process.env.X_ZOHO_CATALYST_LISTEN_PORT) || 3000
    await fastify.listen({ port, host: '0.0.0.0' })
  } catch (err) {
    fastify.log.error(err)
    process.exit(1)
  }
}

start()
```

**package.json:**
```json
{
  "scripts": { "start": "node server.js" },
  "dependencies": { "fastify": "^4.24.0" }
}
```

---

## Hapi

**Startup command:** `node index.js`

```javascript
const Hapi = require('@hapi/hapi')

const init = async () => {
  const server = Hapi.server({
    port: process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000,
    host: '0.0.0.0'
  })

  server.route({
    method: 'GET',
    path: '/',
    handler: (request, h) => ({ status: 'ok', framework: 'hapi' })
  })

  await server.start()
  console.log(`Hapi server running on ${server.info.uri}`)
}

process.on('unhandledRejection', (err) => {
  console.error(err)
  process.exit(1)
})

init()
```

**package.json:**
```json
{
  "scripts": { "start": "node index.js" },
  "dependencies": { "@hapi/hapi": "^21.3.2" }
}
```

---

## Koa

**Startup command:** `node app.js`

```javascript
const Koa = require('koa')
const Router = require('@koa/router')

const app = new Koa()
const router = new Router()

router.get('/', (ctx) => {
  ctx.body = { status: 'ok', framework: 'koa' }
})

app.use(router.routes())
app.use(router.allowedMethods())

const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0', () => {
  console.log(`Koa running on port ${port}`)
})
```

**package.json:**
```json
{
  "scripts": { "start": "node app.js" },
  "dependencies": {
    "koa": "^2.14.2",
    "@koa/router": "^12.0.0"
  }
}
```

---

## Restify

**Startup command:** `node server.js`

```javascript
const restify = require('restify')

const server = restify.createServer({ name: 'my-api' })

server.use(restify.plugins.bodyParser())
server.use(restify.plugins.queryParser())

server.get('/', (req, res, next) => {
  res.send({ status: 'ok', framework: 'restify' })
  return next()
})

const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
server.listen(port, '0.0.0.0', () => {
  console.log(`Restify listening on port ${port}`)
})
```

**package.json:**
```json
{
  "scripts": { "start": "node server.js" },
  "dependencies": { "restify": "^11.1.0" }
}
```

---

## NestJS

**Startup command:** `node dist/main.js`

**IMPORTANT:** Build before deploying — `npm run build` generates the `dist/` folder.

```typescript
// src/main.ts
import { NestFactory } from '@nestjs/core'
import { AppModule } from './app.module'

async function bootstrap() {
  const app = await NestFactory.create(AppModule)
  const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
  await app.listen(port, '0.0.0.0')
  console.log(`NestJS running on port ${port}`)
}
bootstrap()
```

**Deploy steps:**
```bash
npm run build          # generates dist/
catalyst deploy        # deploys dist/ + node_modules
```

**package.json:**
```json
{
  "scripts": {
    "build": "nest build",
    "start": "node dist/main.js",
    "start:prod": "node dist/main.js"
  }
}
```

**app-config.json:**
```json
{
  "command": "node dist/main.js",
  "stack": "nodejs"
}
```

---

## Next.js (SSR)

**Startup command:** `npm run start`

**IMPORTANT:** Run `npm run build` before deploying.

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Required for Catalyst — use standard HTTP server
}
module.exports = nextConfig
```

**package.json:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start -p $X_ZOHO_CATALYST_LISTEN_PORT"
  }
}
```

**app-config.json:**
```json
{
  "command": "sh -c \"npm run start\"",
  "stack": "nodejs"
}
```

**Deploy steps:**
```bash
npm run build          # generates .next/ folder
catalyst deploy        # deploy the built app
```

---

## app-config.json Template

```json
{
  "name": "my-node-app",
  "stack": "nodejs",
  "command": "node app.js",
  "port": null,
  "memory": 256,
  "env_variables": {
    "NODE_ENV": "production",
    "ZOHO_CLIENT_ID": "",
    "ZOHO_CLIENT_SECRET": "",
    "ZOHO_REFRESH_TOKEN": "",
    "ZOHO_BOOKS_ORG_ID": "",
    "ZOHO_ACCOUNTS_URL": "https://accounts.zoho.com"
  }
}
```

---

## Custom Runtime (Docker)

For Node.js versions not natively supported (e.g. Node 22) or special setups:

**Dockerfile:**
```dockerfile
FROM node:20-slim

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .

ENV X_ZOHO_CATALYST_LISTEN_PORT=8080
EXPOSE 8080

CMD ["node", "app.js"]
```

**Deploy:**
```bash
docker build -t my-node-app .
catalyst appsail:add   # select "Docker Image"
catalyst deploy
```

> Catalyst only supports OCI-compliant images for **Linux AMD64 (x86-64)**.
> Registries: Docker Hub, AWS ECR, Google Artifact Registry, local Docker.
