# Aerosync Test App

A local sandbox demo of the Aerosync open banking widget, with Aeropay user creation and Dwolla ACH payouts. It runs as a "PayMe" mobile app mockup served by an Express server.

## What it demonstrates

- **Linking a bank:** the Aerosync widget, then account details, balance, identity and transactions.
- **MFA on a data job:** a data job waits on the bank's security question, and the app relaunches the widget so the user can answer it.
- **Reconnecting a bank:** the app simulates an expired connection, locks the payout, and reopens the widget in reconnect mode. The connection ID stays the same.

The sandbox test guide at the top of the page holds the test logins and step-by-step instructions for each demo. The API log on the left shows every real request and response.

## Setup

```bash
cp .env.example .env   # fill in your sandbox credentials
npm install
npm start              # http://localhost:3000
```

## ⚠️ Security notice: local development only

**This app has no authentication.** Any request to its API routes, including `/api/dwolla/transfer`, runs without a login or token. It is for sandbox testing on `localhost` only, and the server binds to 127.0.0.1.

**Do not:**
- Deploy this app to a public URL or server
- Share your `.env` file; it's gitignored for a reason
- Use production API credentials with this app

## Architecture

- **`server.js`** — Express backend with 17 routes. It caches tokens for Aerosync, Aeropay and Dwolla, keeps all keys server-side, and checks that a connection belongs to the user before it asks for a reconnect token.
- **`public/index.html`** — single-file plain JavaScript frontend: the phone mockup, the sandbox test guide, the API log and the Dev Panel.
- **`users.json`** — local flat-file user store, gitignored and created on first use. It also holds each user's saved connection IDs.

See `CLAUDE.md` for the route list and the main code patterns.

## Environment variables

See `.env.example` for the required keys. You need sandbox credentials for:
- **Aerosync** — open banking widget and data APIs
- **Aeropay** — merchant user creation
- **Dwolla** — ACH customers and transfers. Also set `DWOLLA_MASTER_FUNDING_SOURCE`
