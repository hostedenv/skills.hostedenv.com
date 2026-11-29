---
name: hostedenv-artifacts
description: >-
  Create, list, update, publish, and delete Hostedenv Artifacts via the
  Hostedenv HTTP API (personal XOR organization ownership). Use when the user
  mentions Hostedenv artifacts, publicId share links, unlisted/public
  visibility, artifact quotas, or asks the agent to create/manage files,
  HTML pages, or documents as Hostedenv Artifacts.
metadata:
  author: hostedenv
  version: "0.1.0"
  homepage: https://github.com/hostedenv/skills.hostedenv.com
---

# Hostedenv Artifacts

Manage **Hostedenv Artifacts** — first-class shareable objects with ownership that is either **personal** (user) or **organization** (XOR), never both.

This skill talks to the Hostedenv control-plane API. It is unrelated to the in-app AI Registry “Skills” product.

## Prerequisites

1. Base URL: `HOSTEDENV_API_URL` or default `https://hostedenv.com`.
2. Bearer token: `HOSTEDENV_TOKEN` (user session/JWT or user API key). For org-owned artifacts, a user token with org membership **or** an organization API key is required.
3. Never print or commit the token. Prefer env vars over pasting secrets into chat.

```bash
export HOSTEDENV_API_URL=https://hostedenv.com
export HOSTEDENV_TOKEN='…'
```

Helper:

```bash
API="${HOSTEDENV_API_URL:-https://hostedenv.com}"
auth=(-H "Authorization: Bearer $HOSTEDENV_TOKEN" -H "Content-Type: application/json")
```

For the full endpoint table and payloads, read `reference/api.md`.

## Ownership rules (v1)

| Context | Owner fields | List/create base path |
|---------|--------------|------------------------|
| Personal | `ownerUserId` set, `organizationId` null | `$API/api/artifacts` |
| Organization | `organizationId` set, `ownerUserId` null | `$API/api/organizations/:orgId/artifacts` |

- Always set `createdByUserId` server-side (audit). Do not invent ownership.
- Ask the user whether the artifact is **personal** or **org** when unclear.
- Never invent `orgId`. Resolve from user context, CLI config, or ask.
- Org operations require scopes: `artifacts:read`, `artifacts:write`, `artifacts:publish`, `artifacts:admin` (delete).

## Quick workflows

### List personal

```bash
curl -sS "${auth[@]}" "$API/api/artifacts"
# filters: ?q=&kind=file|html|document&status=draft|published|archived&visibility=private|unlisted|public
```

### Create personal

```bash
curl -sS "${auth[@]}" -X POST "$API/api/artifacts" \
  -d '{"name":"Release notes","kind":"document","description":"…","tags":["release"]}'
```

### Create for organization

```bash
curl -sS "${auth[@]}" -X POST "$API/api/organizations/$ORG_ID/artifacts" \
  -d '{"name":"Internal RFC","kind":"document"}'
```

### Get / update / delete

```bash
curl -sS "${auth[@]}" "$API/api/artifacts/$ARTIFACT_ID"
curl -sS "${auth[@]}" -X PATCH "$API/api/artifacts/$ARTIFACT_ID" \
  -d '{"status":"published","visibility":"unlisted"}'
curl -sS "${auth[@]}" -X DELETE "$API/api/artifacts/$ARTIFACT_ID"
```

Org-scoped CRUD mirrors under `/api/organizations/$ORG_ID/artifacts/$ARTIFACT_ID`. Authz still follows ownership + scopes (personal owner always; org needs scopes).

### Versions & usage

```bash
curl -sS "${auth[@]}" "$API/api/artifacts/$ARTIFACT_ID/versions"
curl -sS "${auth[@]}" "$API/api/artifacts/usage"
curl -sS "${auth[@]}" "$API/api/organizations/$ORG_ID/artifacts/usage"
```

### Public / unlisted share (no auth)

Only when `visibility` is `unlisted` or `public` (and not archived):

```bash
curl -sS "$API/api/public/artifacts/$PUBLIC_ID"
```

Return the `publicId` and a suggested link when the user asks to share.

## Agent behavior

1. Confirm personal vs organization before create when ambiguous.
2. Prefer `slug` only when the user cares; otherwise let the API slugify `name`.
3. Default create: `kind` = `file` or `document` as fits; leave `visibility` private until asked to publish.
4. Publishing to `unlisted`/`public` or `status: published` needs `artifacts:publish` on org artifacts.
5. Deleting org artifacts needs `artifacts:admin`. Confirm before DELETE.
6. On `403`/`404`, explain scopes or wrong ownership without leaking other tenants’ existence.
7. Respect quotas from `/usage` before bulk creates.
8. **Upload / object storage is not available yet** — versions may have `storageKey: null`. Create metadata + share links only; do not claim file bytes were uploaded.

## UI

Humans can also use https://hostedenv.com/artifacts (personal works without selecting an org).
