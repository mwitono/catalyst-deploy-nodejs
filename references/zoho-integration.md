# Zoho Integration from Catalyst Node.js Apps

Connecting your Catalyst Node.js AppSail app to Zoho Books, CRM, Desk, and other Zoho services.

---

## Integration Methods (Choose One)

| Method | Best for | Token management |
|---|---|---|
| **Direct REST API** | AppSail apps, full control | Manual refresh (helper included below) |
| **Connections** (Cloud Scale) | Catalyst Functions | Automatic via Catalyst |
| **Connectors** (SDK) | Functions with Node.js SDK | Automatic via Cache |

---

## Method 1: Direct REST API (Recommended for AppSail)

### Step 1 — Register at Zoho API Console

1. Go to [https://api-console.zoho.com](https://api-console.zoho.com)
2. Click **Add Client** → choose **Self Client** (same org)
3. Copy **Client ID** and **Client Secret**
4. Click **Generate Code** tab → enter scopes → copy **Grant Token**

### Step 2 — Generate Refresh Token (one-time)

```bash
curl -X POST https://accounts.zoho.com/oauth/v2/token \
  -d "code=YOUR_GRANT_CODE" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "redirect_uri=https://www.zoho.com/books" \
  -d "grant_type=authorization_code"
```

Save the `refresh_token` — this is your permanent credential.

### Step 3 — Store as Catalyst Environment Variables

In `app-config.json`:
```json
{
  "env_variables": {
    "ZOHO_CLIENT_ID": "your_client_id",
    "ZOHO_CLIENT_SECRET": "your_client_secret",
    "ZOHO_REFRESH_TOKEN": "your_refresh_token",
    "ZOHO_BOOKS_ORG_ID": "your_books_org_id",
    "ZOHO_ACCOUNTS_URL": "https://accounts.zoho.com"
  }
}
```

### Step 4 — Token Helper Module

Create `zohoAuth.js` in your project:

```javascript
const axios = require('axios')

let tokenCache = { accessToken: null, expiresAt: 0 }

async function getAccessToken() {
  const now = Date.now()

  // Return cached token if still valid (with 60s buffer)
  if (tokenCache.accessToken && now < tokenCache.expiresAt - 60000) {
    return tokenCache.accessToken
  }

  const params = new URLSearchParams({
    refresh_token: process.env.ZOHO_REFRESH_TOKEN,
    client_id: process.env.ZOHO_CLIENT_ID,
    client_secret: process.env.ZOHO_CLIENT_SECRET,
    grant_type: 'refresh_token'
  })

  const response = await axios.post(
    `${process.env.ZOHO_ACCOUNTS_URL}/oauth/v2/token`,
    params.toString(),
    { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
  )

  const { access_token, expires_in } = response.data
  tokenCache = {
    accessToken: access_token,
    expiresAt: now + (expires_in * 1000)
  }

  return access_token
}

module.exports = { getAccessToken }
```

---

## Zoho Books API Examples (Node.js)

### Get Invoices

```javascript
const axios = require('axios')
const { getAccessToken } = require('./zohoAuth')

async function getInvoices(status = null) {
  const token = await getAccessToken()
  const orgId = process.env.ZOHO_BOOKS_ORG_ID

  const params = { organization_id: orgId }
  if (status) params.status = status  // 'unpaid', 'paid', 'overdue'

  const response = await axios.get(
    'https://www.zohoapis.com/books/v3/invoices',
    {
      headers: { Authorization: `Zoho-oauthtoken ${token}` },
      params
    }
  )

  return response.data.invoices || []
}

// Usage
const unpaid = await getInvoices('unpaid')
```

### Create Invoice

```javascript
async function createInvoice(customerId, lineItems) {
  const token = await getAccessToken()
  const orgId = process.env.ZOHO_BOOKS_ORG_ID

  const response = await axios.post(
    'https://www.zohoapis.com/books/v3/invoices',
    { customer_id: customerId, line_items: lineItems },
    {
      headers: {
        Authorization: `Zoho-oauthtoken ${token}`,
        'Content-Type': 'application/json'
      },
      params: { organization_id: orgId }
    }
  )

  return response.data
}
```

### Get Contacts

```javascript
async function getContacts(contactType = 'customer') {
  const token = await getAccessToken()
  const orgId = process.env.ZOHO_BOOKS_ORG_ID

  const response = await axios.get(
    'https://www.zohoapis.com/books/v3/contacts',
    {
      headers: { Authorization: `Zoho-oauthtoken ${token}` },
      params: { organization_id: orgId, contact_type: contactType }
    }
  )

  return response.data.contacts || []
}
```

### Get Expenses

```javascript
async function getExpenses(fromDate = null, toDate = null) {
  const token = await getAccessToken()
  const orgId = process.env.ZOHO_BOOKS_ORG_ID

  const params = { organization_id: orgId }
  if (fromDate) params.date_start = fromDate  // 'YYYY-MM-DD'
  if (toDate) params.date_end = toDate

  const response = await axios.get(
    'https://www.zohoapis.com/books/v3/expenses',
    {
      headers: { Authorization: `Zoho-oauthtoken ${token}` },
      params
    }
  )

  return response.data.expenses || []
}
```

---

## Express Route Example (Full Integration)

```javascript
const express = require('express')
const { getInvoices, getContacts } = require('./zohoBooks')

const app = express()
app.use(express.json())

// GET /invoices?status=unpaid
app.get('/invoices', async (req, res) => {
  try {
    const { status } = req.query
    const invoices = await getInvoices(status)
    res.json({ count: invoices.length, invoices })
  } catch (err) {
    res.status(500).json({ error: err.message })
  }
})

// GET /contacts
app.get('/contacts', async (req, res) => {
  try {
    const contacts = await getContacts()
    res.json({ count: contacts.length, contacts })
  } catch (err) {
    res.status(500).json({ error: err.message })
  }
})

const port = process.env.X_ZOHO_CATALYST_LISTEN_PORT || 3000
app.listen(port, '0.0.0.0')
```

---

## Zoho Books API Scopes Reference

| Scope | Access |
|---|---|
| `ZohoBooks.invoices.READ` | Read invoices |
| `ZohoBooks.invoices.CREATE` | Create/update invoices |
| `ZohoBooks.invoices.DELETE` | Delete invoices |
| `ZohoBooks.contacts.READ` | Read customers/vendors |
| `ZohoBooks.contacts.CREATE` | Create contacts |
| `ZohoBooks.expenses.READ` | Read expenses |
| `ZohoBooks.expenses.CREATE` | Create expenses |
| `ZohoBooks.reports.READ` | Read reports |
| `ZohoBooks.payments.READ` | Read payments |
| `ZohoBooks.fullaccess.all` | Full access |

---

## Zoho CRM Integration (Node.js)

```javascript
async function getCRMLeads() {
  const token = await getAccessToken()  // Scope: ZohoCRM.modules.leads.READ

  const response = await axios.get(
    'https://www.zohoapis.com/crm/v3/Leads',
    { headers: { Authorization: `Zoho-oauthtoken ${token}` } }
  )

  return response.data.data || []
}
```

---

## Zoho Desk Integration (Node.js)

```javascript
const DESK_ORG_ID = process.env.ZOHO_DESK_ORG_ID || '666926728'

async function getTickets(status = 'open') {
  const token = await getAccessToken()  // Scope: Desk.tickets.READ

  const response = await axios.get(
    'https://desk.zoho.com/api/v1/tickets',
    {
      headers: {
        Authorization: `Zoho-oauthtoken ${token}`,
        orgId: DESK_ORG_ID
      },
      params: { status }
    }
  )

  return response.data.data || []
}
```

---

## Method 2: Catalyst Connections (for Functions)

If using Catalyst Serverless Functions (not AppSail), use the Node.js SDK Connector:

```javascript
const catalyst = require('zcatalyst-sdk-node')

module.exports = async (context, basicIO) => {
  const app = catalyst.initialize(context)

  const connector = app.connection({
    ZohoBooksConnector: {
      client_id: 'YOUR_CLIENT_ID',
      client_secret: 'YOUR_CLIENT_SECRET',
      auth_url: 'https://accounts.zoho.com/oauth/v2/auth',
      refresh_url: 'https://accounts.zoho.com/oauth/v2/token',
      refresh_token: 'YOUR_REFRESH_TOKEN',
      refresh_in: 3600
    }
  }).getConnector('ZohoBooksConnector')

  const accessToken = await connector.getAccessToken()
  // Use accessToken in Zoho Books API calls
}
```

---

## Event-Driven: Signals + Zoho Books

For real-time reactions to Zoho Books events (invoice paid, new contact, etc.):

1. **Console → Signals → Publishers → Add Publisher → Zoho Books**
2. Select your Zoho Books organization
3. Create a **Rule**: pick event (e.g. `Invoice Updated`)
4. Add filter (e.g. `status = "paid"`)
5. Set **Target** to your Catalyst Function or AppSail webhook endpoint

No manual OAuth needed — Signals connects to Zoho Books internally.

---

## Data Center Domains

| Region | Zoho Accounts URL | Zoho API URL |
|---|---|---|
| Global (US) | `https://accounts.zoho.com` | `https://www.zohoapis.com` |
| India (IN) | `https://accounts.zoho.in` | `https://www.zohoapis.in` |
| Europe (EU) | `https://accounts.zoho.eu` | `https://www.zohoapis.eu` |
| Australia (AU) | `https://accounts.zoho.com.au` | `https://www.zohoapis.com.au` |

> For Indonesia, use the global (US) data center. Confirm at:
> **Zoho Books → Settings → Organization Profile → Data Center**.
