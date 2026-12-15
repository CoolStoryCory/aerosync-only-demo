# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Running the app

```bash
npm start          # node server.js
```

The server listens on `http://localhost:3000`, bound to 127.0.0.1 only. Set `PORT` in `.env` to change the port. The server serves the frontend as one static file, `public/index.html`.

## Environment setup

Copy `.env.example` to `.env` and fill in sandbox credentials for three services:
- **Aerosync** — the open banking widget and data APIs
- **Aeropay** — merchant user creation
- **Dwolla** — ACH customers, funding sources and transfers

`.env` also needs `DWOLLA_MASTER_FUNDING_SOURCE`, the URL of the Dwolla master funding source. It is not in the example file.

## Architecture

**Backend:** `server.js`, an Express app with 17 routes, about 720 lines. It caches a token for each of the three APIs, holds every API key, and returns a `_debug` log with each response.

**Frontend:** `public/index.html`, about 2,200 lines of plain JavaScript, HTML and CSS with no build step. It has three areas:
- **The phone:** a "PayMe" app with six screens: Welcome, Sign in, Create account, Link bank, Home and Success.
- **The sandbox test guide**, at the top: the Aerobank test logins, plus two tabs, **MFA on a data job** and **Reconnect a bank**. Each tab has steps, a live status card and a timeline.
- **The API log**, on the left, and the **Dev Panel**, on the right: every request and response, and buttons for each API.

**Data:** users are stored in `users.json`, newest first. It is gitignored. Each user has a `connections` list: the connection IDs the app saved after a link. The reconnect demo works only for those.

## API routes

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/users` | List saved users |
| POST | `/api/user` | Create a user in Aeropay and Dwolla |
| POST | `/api/user/:uuid/connections` | Save a `connectionId` on a user after a link |
| POST | `/api/aerosync/token` | Widget token. With `reconnectAttempt: true` and `connectionId`, a reconnect token, but only for a connection saved on that user. Otherwise 403, and Aerosync is never called |
| GET | `/api/aerosync/account/:connectionId` | Account details, including `connectionStatus` |
| GET | `/api/aerosync/balance/:connectionId` | Cached balance |
| GET | `/api/aerosync/identity/:connectionId` | Identity. Older route: the server waits for the job |
| GET | `/api/aerosync/transactions/:connectionId` | Transactions. Older route: the server waits for the job |
| POST | `/api/jobs/:connectionId` | Start a data job: `identity`, `balance`, `transactions` or `aeropass_transactions`. Returns 409 on AC-112 |
| GET | `/api/jobs/:connectionId/:jobId` | Job status, including `pending_mfa` |
| GET | `/api/jobs/:connectionId/:jobId/result` | Job results |
| GET | `/api/aerosync/users/:uuid/connections` | All of the user's Aeropass connections |
| GET | `/api/aerosync/users/:uuid/connections/:connectionId/transactions` | Aeropass transactions. The server waits out AC-112 |
| DELETE | `/api/aerosync/users/:uuid/connections/:connectionId/transactions` | Delete stored transactions. Destructive; the connection stays linked |
| GET | `/api/dwolla/master` | Master funding source |
| POST | `/api/dwolla/funding-source` | Create the customer's funding source |
| POST | `/api/dwolla/transfer` | Send the payout |

## Key patterns

- **Secrets stay on the server.** The `_debug` logs redact API keys, secrets and API access tokens, and mask widget tokens. Keep it that way for any new route.
- **The data-job runner lives in the browser** (`runJob`). It runs one job at a time and checks the status every 3 seconds. On `pending_mfa`, it shows a banner, then relaunches the widget with `handleMFA`, `jobId` and `connectionId`. A job waiting on MFA can sit for 5 minutes, far longer than one request should stay open.
- **One reader for the connection ID** (`readConnectionId`). The link and reconnect flows both read `onSuccess` in this order: `connectionId`, `user_id`, `accounts[0].connectionId`. Neither reads `user_password`, which holds a secret paired with the connection.
- **The reconnect demo** (the "Reconnect demo" section of the script):
  - The expired connection is simulated in the browser only (`reconn.sim`). Nothing fake goes to the server, and the API log shows only real answers. Sandbox connections never expire.
  - The token, the widget and the status check are real.
  - After a reconnect, the app reads `connectionStatus`, clears the simulation, then refreshes the balance and transactions. It retries on AC-112, because Aerosync runs its own data pull right after a reconnect. It does not create a second Dwolla funding source.
  - The simulation and the MFA test lock each other out. Keep it that way.
- **Widget behavior worth knowing** (Web SDK 2.1.4, observed in sandbox Dec 2026):
  - After `onSuccess`, the SDK removes its own iframe and does not call `onClose`. Close any overlay inside `onSuccess`.
  - On an error, the widget shows its own error screen and stays open; `onError` gets a text string such as `Type: … | Code: AC-155 | Message: …`. React when the widget closes, not on `onError`.
  - With multi-account linking on, `onSuccess` is `{ accounts: [{ connectionId, … }], aeroPassUserUuid, clientName }`, the same after a reconnect.
- **Expected error codes:** AC-111, AC-114 and AC-115 mean a manually linked or unsupported account. The app handles them; they are not failures.

## Sandbox facts

- Aerobank test logins are in the test guide. `sync` / `no_mfa` links with no security question.
- The configuration in `CONFIGURATION_ID` uses the Aerostub sign-in mock. The sign-in code is `0000`, and it sends no real text.
- The reconnect token request takes about 5 seconds in sandbox.
