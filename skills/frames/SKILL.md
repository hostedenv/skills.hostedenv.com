---
name: frames
description: >-
  Create, list, update, version, publish, and delete personal Frames via the
  Hostedenv HTTP API. Use when the user mentions Frames, Hostedenv Frames,
  publicId share links, unlisted/public visibility, frame quotas, frame
  versions, or asks the agent to create/manage messages, contexts, results,
  documents, HTML pages, or files as Frames.
metadata:
  author: hostedenv
  version: "0.4.4"
  homepage: https://github.com/hostedenv/skills.hostedenv.com
  product: https://hostedenv.com/products/frames
---

# Frames

**Frames** is an independent product on the [Hostedenv](https://hostedenv.com)
platform: typed, versioned objects for communication between agents and humans
(messages, contexts, results, documents, HTML, files).

It uses Hostedenv identity and HTTP APIs, but it is its own product surface —
not a generic Hostedenv admin skill. Prefer Frames endpoints and product docs
over unrelated platform APIs.

This skill covers **personal Frames only** (`/api/frames` owned by the signed-in
user). Do not use organization-scoped frame routes.

Install:

```bash
npx skills add hostedenv/skills.hostedenv.com
```

---

## 1. Authentication (do this first)

Every mutating or private Frames call needs a Bearer token. Use the **same
Hostedenv auth as MCP / agents** — **not** the CLI OAuth flow. Do not assume
`henv` is installed. Do not invent tokens or paste secrets into chat.

### Fixed product domain

```text
https://hostedenv.com
```

| Purpose | URL |
|---------|-----|
| Sign-in | `https://hostedenv.com/auth/sign-in` |
| Sign-up | `https://hostedenv.com/auth/sign-up` |
| API root | `https://hostedenv.com/api` |
| Agent/MCP OAuth metadata | `https://hostedenv.com/.well-known/oauth-protected-resource` |

**Do not use** `/cli/auth` or `/api/auth/cli/*` (CLI-only).

### What the agent must do

1. Before the first Frames API call, authenticate via
   [`reference/auth.md`](./reference/auth.md):
   - open **`/auth/sign-in`** or **`/auth/sign-up`** (or social start
     `/api/auth/oauth/{provider}/start`), **or**
   - follow MCP discovery at `/.well-known/oauth-protected-resource`
   - then `POST /api/auth/oauth/complete` (or login API if the user opts in)
2. Tell the user:
   - **No session** → complete **sign-in** or **sign-up**.
   - **Already signed in** → continue / confirm on Hostedenv.
3. Keep `token` / `sessionId` in memory only; **never** print, log, commit, or
   paste them into chat. Full rules: [`reference/auth.md`](./reference/auth.md)
   → **Security rules for agents**.
4. On `401`, try refresh **once** with `sessionId`; if it fails, clear secrets
   and re-auth.

### After auth — calling the API

```bash
API="https://hostedenv.com"
TOKEN="<access token from /api/auth/oauth/complete or login>"
auth=(-H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json")
```

Optional headless fallback only if the user already supplies a token:
`HOSTEDENV_TOKEN` (never commit or echo).

---

## 2. Ownership

Frames in this skill are **personal**: the signed-in user is the owner
(`ownerUserId`). List and create against `$API/api/frames` only.

Do **not** call `/api/organizations/:orgId/frames` or invent an `orgId`.

Endpoint tables and payloads: [`reference/api.md`](./reference/api.md).

---

## 3. Quick workflows

### List / create

```bash
curl -sS "${auth[@]}" "$API/api/frames"
curl -sS "${auth[@]}" -X POST "$API/api/frames" \
  -d '{"name":"Release notes","kind":"document","tags":["release"]}'
```

### Files (versioned paths)

Files live under `frames/{frameId}/v{version}/{relativePath}`. Uploads target
`currentVersion`; use `?version=N` on `GET` to read an older version.

```bash
curl -sS "${auth[@]}" -X PUT "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"index.md","contentBase64":"IyBIZWxsbwo=","contentType":"text/markdown"}'

curl -sS "${auth[@]}" -X POST "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"report.pdf","contentType":"application/pdf"}'

curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files"
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files/index.md"
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files/index.md?version=1"
```

### Versions / publish / delete / usage

```bash
curl -sS "${auth[@]}" -X POST "$API/api/frames/$FRAME_ID/versions" \
  -d '{"notes":"v2 layout update"}'

curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/versions"
curl -sS "${auth[@]}" -X PATCH "$API/api/frames/$FRAME_ID" \
  -d '{"status":"published","visibility":"unlisted"}'
curl -sS "${auth[@]}" -X DELETE "$API/api/frames/$FRAME_ID"
curl -sS "${auth[@]}" "$API/api/frames/usage"
```

### Public / unlisted share (no auth)

```bash
curl -sS "$API/api/public/frames/$PUBLIC_ID"
```

---

## 4. Agent behavior checklist

1. **Auth first** — same Hostedenv agent/MCP auth
   (`/auth/sign-in` · `/auth/sign-up` · `/api/auth/oauth/*` · well-known).
   Never `/cli/auth`. No `henv` required.
2. **Security** — never expose `token` / `sessionId` / passwords; no secrets in
   chat/logs. See [`reference/auth.md`](./reference/auth.md) security rules.
3. Use **personal** `/api/frames` only — never org-scoped frame routes.
4. Default `visibility=private` until asked to publish.
5. Respect `/api/frames/usage` quotas.
6. Open a new version (`POST /api/frames/:frameId/versions`) before uploading
   breaking revisions when previous versions should remain intact.

---

## 5. Product & docs

| Resource | URL |
|----------|-----|
| Frames product | https://hostedenv.com/products/frames |
| Frames library (signed-in) | https://hostedenv.com/frames |
| Sign-in / sign-up | https://hostedenv.com/auth/sign-in · /auth/sign-up |
| Agent/MCP OAuth metadata | https://hostedenv.com/.well-known/oauth-protected-resource |
| HTTP API root | https://hostedenv.com/api |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
| API reference | [`reference/api.md`](./reference/api.md) |
