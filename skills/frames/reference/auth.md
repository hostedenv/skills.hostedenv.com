# Frames — authentication reference

Frames uses **Hostedenv identity** — the same auth surface as **MCP and other
agents**. Do **not** use the Hostedenv **CLI** OAuth (`/cli/auth`,
`/api/auth/cli/*`). Do not invent or hard-code tokens.

## Fixed domain

| Purpose | URL |
|---------|-----|
| Product / API host | `https://hostedenv.com` |
| Sign-in (web) | `https://hostedenv.com/auth/sign-in` |
| Sign-up (web) | `https://hostedenv.com/auth/sign-up` |
| API root | `https://hostedenv.com/api` |
| OAuth protected-resource metadata (MCP / agents) | `https://hostedenv.com/.well-known/oauth-protected-resource` |

Use this host for production Frames work. Only change the host if the user
explicitly asks for a local or staging environment.

---

## Shared agent / MCP / skills auth (use this)

Skills, MCP clients, and other agents share these Hostedenv routes — **not**
the CLI loopback flow.

### A. Interactive web (preferred for humans)

1. Before the first private Frames call, open the browser to Hostedenv auth:
   - No account → `https://hostedenv.com/auth/sign-up`
   - Existing account → `https://hostedenv.com/auth/sign-in`
2. Tell the user clearly:
   - **No session** → complete **sign-in** or **sign-up**.
   - **Already signed in** → they may only need to confirm / continue.
3. After the browser has an active Hostedenv/Clerk session, obtain an API
   session token:

   ```http
   POST https://hostedenv.com/api/auth/oauth/complete
   Authorization: Bearer <clerk-session-jwt>
   Accept: application/json
   ```

   Successful body (shape):

   ```json
   {
     "token": "…",
     "sessionId": "…",
     "user": { "id": "…", "email": "…", "name": "…" }
   }
   ```

4. Use `token` as `Authorization: Bearer <token>` on Frames API calls.
5. Keep `token` / `sessionId` in memory only — never print them.

Optional `redirect_url` on sign-in/sign-up can return the user to a page you
control after auth (URL-encoded query param supported by the platform pages).

### B. Social OAuth (same pages / APIs as the platform)

Providers: `github` | `google` | `microsoft` | `apple`.

1. Start (redirect the user):

   ```http
   GET https://hostedenv.com/api/auth/oauth/{provider}/start?redirect_uri=<callback>
   ```

2. Hostedenv completes provider login and lands on the platform OAuth callback
   path (`/auth/oauth/callback` via `/api/auth/oauth/callback`).
3. With an active Clerk session, call `POST /api/auth/oauth/complete` as above.

Do not send the user through `/cli/auth`.

### C. MCP-style OAuth discovery

MCP and compatible agents can discover the auth server from:

```http
GET https://hostedenv.com/.well-known/oauth-protected-resource
```

That metadata points at Hostedenv’s configured auth server (Clerk). After the
client obtains a Bearer credential accepted by Hostedenv, call Frames with the
same `Authorization: Bearer …` header used for MCP (`POST /api/mcp`).

### D. Email / password API (when the user opts in)

Only if the user explicitly wants password auth in-band (no browser):

```http
POST https://hostedenv.com/api/auth/login
Content-Type: application/json

{ "email": "…", "password": "…" }
```

Register:

```http
POST https://hostedenv.com/api/auth/register
Content-Type: application/json
```

Prefer web sign-in/sign-up (A) or social OAuth (B) over asking for passwords in
chat.

### E. Refresh

```http
POST https://hostedenv.com/api/auth/refresh
Content-Type: application/json

{ "sessionId": "…" }
```

On `401`, try refresh **once**; if it fails, clear credentials and re-auth
(A–D). Sanity check: `GET https://hostedenv.com/api/auth/me`.

---

## Do not use (CLI-only)

These exist for the Hostedenv CLI (`henv`), **not** for skills / MCP / agents:

- `https://hostedenv.com/cli/auth`
- `POST /api/auth/cli/authorize`
- `POST /api/auth/cli/exchange`

---

## Calling Frames after auth

```bash
API="https://hostedenv.com"
auth=(-H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json")

curl -sS "${auth[@]}" "$API/api/auth/me"
curl -sS "${auth[@]}" "$API/api/frames"
```

Public/unlisted share links (`GET /api/public/frames/:publicId`) need **no**
Bearer token.

---

## Fallback: user-supplied token

Only when the user already has a token (CI / headless):

```bash
export HOSTEDENV_TOKEN='…'
```

Never commit, log, or echo the value. Prefer interactive web / OAuth whenever
possible. Frames in this skill are personal — authorize as the end user.

---

## Security rules for agents (mandatory)

Treat these as hard constraints.

### Secrets hygiene

- **Never** print, quote, summarize, or paste `token`, `sessionId`, provider
  codes, passwords, or `HOSTEDENV_TOKEN` into chat, screenshots, commits, issue
  bodies, or tool logs.
- If a command would echo secrets (`curl -v`, `set -x`, dumping env), strip
  `Authorization` and secret fields from anything shown to the user.
- Store credentials only in **process memory** (or a short-lived env var the
  agent controls). Do not write them into the workspace or skill docs unless
  the user explicitly asks to persist them securely.
- When debugging auth failures, report only high-level status (`401`,
  “complete failed”) — never the secret values.

### Browser / OAuth hygiene

- Send humans to **`/auth/sign-in`**, **`/auth/sign-up`**, or
  **`/api/auth/oauth/{provider}/start`** — never `/cli/auth`.
- Prefer Hostedenv-hosted pages so sign-in/sign-up and authorize stay on
  `https://hostedenv.com`.
- Do not reuse authorization codes or one-shot tickets across attempts.
- On auth failure, clear in-memory credentials and start over.

### Session lifetime

- Prefer re-auth over long-lived copied tokens.
- Refresh at most once per `401`; then clear and re-auth.
- Do not share one Bearer token across unrelated users or machines.

### User interaction

- Never ask for passwords or raw tokens in chat when web OAuth / sign-in is
  available.
- Explain that authentication happens on **Hostedenv** in the browser (or via
  the shared agent/MCP OAuth APIs) — the agent only receives a Bearer session
  afterward.
- If the user refuses auth, stop private Frames calls rather than inventing
  credentials.
