---
name: hostedenv-frames
description: >-
  Create, list, update, version, publish, and delete Hostedenv Frames via the
  Hostedenv HTTP API (personal XOR organization ownership). Use when the user
  mentions Hostedenv frames, publicId share links, unlisted/public visibility,
  frame quotas, frame versions, or asks the agent to create/manage messages,
  contexts, results, documents, HTML pages, or files as Hostedenv Frames.
metadata:
  author: hostedenv
  version: "0.3.0"
  homepage: https://github.com/hostedenv/skills.hostedenv.com
---

# Hostedenv Frames

Manage **Hostedenv Frames** — typed shareable objects for agent communication
and delivery. Ownership is **personal XOR organization**: a frame belongs
either to a single user (`ownerUserId`) or to an organization
(`organizationId`), never both.

Install this skill into your agents with:

```bash
npx skills add hostedenv/skills.hostedenv.com
```

## Prerequisites

```bash
henv login
# optional: export an API key for non-interactive agents
export HOSTEDENV_TOKEN='ak_…'
```

Auth for API calls: Bearer token from the Hostedenv session (`henv login`) or
an API key via `HOSTEDENV_TOKEN`. Never print or commit tokens.

```bash
API="${HOSTEDENV_API_URL:-https://hostedenv.com}"
TOKEN="${HOSTEDENV_TOKEN:?set HOSTEDENV_TOKEN or use henv login credentials}"
auth=(-H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json")
```

For organization-owned frames, the token must belong to an org member (or an
organization API key). Full endpoint table: `reference/api.md`.

## Ownership scopes

| Scope | Fields | List/create base path |
|-------|--------|------------------------|
| Personal | `ownerUserId` set, `organizationId` null | `$API/api/frames` |
| Organization | `ownerUserId` null, `organizationId` set | `$API/api/organizations/:orgId/frames` |

- Ask personal vs organization when unclear.
- Never invent `orgId`.
- Org scopes: `frames:read`, `frames:write`, `frames:publish`, `frames:admin`.

## Quick workflows

### List / create (personal)

```bash
curl -sS "${auth[@]}" "$API/api/frames"
curl -sS "${auth[@]}" -X POST "$API/api/frames" \
  -d '{"name":"Release notes","kind":"document","tags":["release"]}'
```

### List / create (organization)

```bash
curl -sS "${auth[@]}" -X POST "$API/api/organizations/$ORG_ID/frames" \
  -d '{"name":"Internal RFC","kind":"document"}'
```

### Upload / list / download files (versioned paths)

Files live under versioned paths (`frames/{frameId}/v{version}/{relativePath}`).
Uploads target `currentVersion`; pass `?version=N` on `GET` to read an older
version.

```bash
# Upload via JSON (base64)
curl -sS "${auth[@]}" -X PUT "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"index.md","contentBase64":"IyBIZWxsbwo=","contentType":"text/markdown"}'

# Or request a presigned S3 PUT URL for larger files
curl -sS "${auth[@]}" -X POST "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"report.pdf","contentType":"application/pdf"}'

# List / download files (defaults to currentVersion; optional ?version=N)
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files"
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files/index.md"
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files/index.md?version=1"
```

### Versions / publish / delete / usage

```bash
# Open a new version (increments currentVersion and creates a fresh v{N}/ path)
curl -sS "${auth[@]}" -X POST "$API/api/frames/$FRAME_ID/versions" \
  -d '{"notes":"v2 layout update"}'

curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/versions"
curl -sS "${auth[@]}" -X PATCH "$API/api/frames/$FRAME_ID" \
  -d '{"status":"published","visibility":"unlisted"}'
curl -sS "${auth[@]}" -X DELETE "$API/api/frames/$FRAME_ID"
curl -sS "${auth[@]}" "$API/api/organizations/$ORG_ID/frames/usage"
```

### Public / unlisted share (no auth)

```bash
curl -sS "$API/api/public/frames/$PUBLIC_ID"
```

## Agent behavior

1. Confirm personal vs organization before create when ambiguous.
2. Default `visibility=private` until asked to publish.
3. Org publish needs `frames:publish`; delete needs `frames:admin`.
4. Respect `/usage` quotas.
5. Open a new version (`POST /api/frames/:frameId/versions`) before uploading
   breaking revisions when previous versions should remain intact.

## UI

https://hostedenv.com/frames
