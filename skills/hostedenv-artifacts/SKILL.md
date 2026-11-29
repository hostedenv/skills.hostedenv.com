---
name: hostedenv-artifacts
description: >-
  Create, list, update, publish, and delete Hostedenv Artifacts via the
  Hostedenv HTTP API (personal, organization, or team scope). Use when the user
  mentions Hostedenv artifacts, publicId share links, unlisted/public
  visibility, artifact quotas, or asks the agent to create/manage files,
  HTML pages, or documents as Hostedenv Artifacts.
metadata:
  author: hostedenv
  version: "0.2.0"
  homepage: https://github.com/hostedenv/skills.hostedenv.com
---

# Hostedenv Artifacts

Manage **Hostedenv Artifacts** — first-class shareable objects. Every artifact
has an `ownerUserId`. Optionally attach an `organizationId` and/or `teamId`.

Install this skill with:

```bash
hostedenv artifacts configure                         # personal (Artifact only)
hostedenv artifacts configure --org <org>             # + AI Registry Skill
hostedenv artifacts configure --org <org> --team <team>
```

## Prerequisites

```bash
hostedenv login
hostedenv artifacts configure
# or: hostedenv artifacts configure --org <org>
```

Auth for API calls: Bearer token from the Hostedenv session (`hostedenv login`)
or an API key via `HOSTEDENV_TOKEN`. Never print or commit tokens.

```bash
API="${HOSTEDENV_API_URL:-https://hostedenv.com}"
TOKEN="${HOSTEDENV_TOKEN:?set HOSTEDENV_TOKEN or use hostedenv login credentials}"
auth=(-H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json")
```

For org-scoped artifacts, the token must belong to an org member (or an
organization API key). Full endpoint table: `reference/api.md`.

## Ownership scopes

| Scope | Fields | List/create base path |
|-------|--------|------------------------|
| Personal | `ownerUserId` set, `organizationId` null | `$API/api/artifacts` |
| Organization | `ownerUserId` + `organizationId`, `teamId` null | `$API/api/organizations/:orgId/artifacts` |
| Team | `ownerUserId` + `organizationId` + `teamId` | same org path, body/query `teamId` |

- Ask personal vs organization vs team when unclear.
- Never invent `orgId` / `teamId`.
- Org scopes: `artifacts:read`, `artifacts:write`, `artifacts:publish`, `artifacts:admin`.

## Quick workflows

### List / create (personal)

```bash
curl -sS "${auth[@]}" "$API/api/artifacts"
curl -sS "${auth[@]}" -X POST "$API/api/artifacts" \
  -d '{"name":"Release notes","kind":"document","tags":["release"]}'
```

### List / create (organization)

```bash
curl -sS "${auth[@]}" -X POST "$API/api/organizations/$ORG_ID/artifacts" \
  -d '{"name":"Internal RFC","kind":"document"}'
```

### Create (organization + team)

```bash
curl -sS "${auth[@]}" -X POST "$API/api/organizations/$ORG_ID/artifacts" \
  -d '{"name":"Squad RFC","kind":"document","teamId":"'"$TEAM_ID"'"}'
```

### Update / delete / versions / usage

```bash
curl -sS "${auth[@]}" -X PATCH "$API/api/artifacts/$ARTIFACT_ID" \
  -d '{"status":"published","visibility":"unlisted"}'
curl -sS "${auth[@]}" -X DELETE "$API/api/artifacts/$ARTIFACT_ID"
curl -sS "${auth[@]}" "$API/api/artifacts/$ARTIFACT_ID/versions"
curl -sS "${auth[@]}" "$API/api/organizations/$ORG_ID/artifacts/usage"
```

### Public / unlisted share (no auth)

```bash
curl -sS "$API/api/public/artifacts/$PUBLIC_ID"
```

## Agent behavior

1. Confirm personal vs organization vs team before create when ambiguous.
2. Default `visibility=private` until asked to publish.
3. Org publish needs `artifacts:publish`; delete needs `artifacts:admin`.
4. Respect `/usage` quotas.
5. Upload / object storage is not available yet (`storageKey` may be null).

## UI

https://hostedenv.com/artifacts
