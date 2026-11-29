# Hostedenv Artifacts API reference

Base: `{HOSTEDENV_API_URL}/api`  
Auth: `Authorization: Bearer <token>` (except public GET)

Success responses return the JSON body directly. Errors:

```json
{ "error": { "code": "FORBIDDEN", "message": "…" } }
```

## Types

| Field | Values |
|-------|--------|
| `kind` | `file` \| `html` \| `document` |
| `status` | `draft` \| `published` \| `archived` |
| `visibility` | `private` \| `unlisted` \| `public` |

### Artifact object

| Field | Notes |
|-------|--------|
| `id` | UUID |
| `ownerUserId` | Always set (creator / owner user) |
| `organizationId` | Optional org scope; null = personal |
| `teamId` | Optional team scope; requires `organizationId` |
| `createdByUserId` | Always set (audit) |
| `name`, `slug`, `description` | |
| `kind`, `status`, `visibility` | enums above |
| `publicId` | Opaque share token |
| `currentVersion` | int |
| `storageBytes` | current version size (quota) |
| `tags` | string[] |
| `createdAt`, `updatedAt` | ISO timestamps |

### ArtifactVersion

| Field | Notes |
|-------|--------|
| `id`, `artifactId`, `version` | |
| `storageKey` | object storage key; may be `null` until upload ships |
| `contentType`, `byteSize`, `checksum`, `notes` | |
| `createdByUserId`, `createdAt` | |

## Personal endpoints

| Method | Path | Scope / notes |
|--------|------|----------------|
| `GET` | `/artifacts` | List mine. Query: `q`, `kind`, `status`, `visibility` |
| `POST` | `/artifacts` | Create personal |
| `GET` | `/artifacts/usage` | `{ artifactCount, storageBytes, quotas }` |
| `GET` | `/artifacts/:artifactId` | Get if authorized |
| `PATCH` | `/artifacts/:artifactId` | Update if authorized |
| `DELETE` | `/artifacts/:artifactId` | Delete if authorized |
| `GET` | `/artifacts/:artifactId/versions` | List versions |

### Create body

```json
{
  "name": "string (2–160)",
  "slug": "optional-kebab",
  "description": "optional",
  "kind": "file",
  "tags": ["optional"],
  "teamId": "optional (org endpoint only)"
}
```

Defaults on create: `status=draft`, `visibility=private`, version `1` with empty storage.

### Update body (at least one field)

```json
{
  "name": "…",
  "slug": "…",
  "description": "…",
  "status": "published",
  "visibility": "unlisted",
  "tags": ["…"],
  "teamId": "… or null"
}
```

## Organization endpoints

Same shapes under `/organizations/:orgId/artifacts` (+ `/usage`, `/:artifactId`).

| Query | Notes |
|-------|--------|
| `teamId` | Filter by team; `none` / empty = org-wide (no team) |

| Action | Required scope |
|--------|----------------|
| List / get / versions / usage | `artifacts:read` |
| Create / metadata edit | `artifacts:write` |
| `visibility` unlisted/public or `status` published | `artifacts:publish` |
| Delete | `artifacts:admin` |

## Public endpoint

| Method | Path | Auth |
|--------|------|------|
| `GET` | `/public/artifacts/:publicId` | none |

Returns a **subset** of fields when `visibility` is `unlisted` or `public` and not archived. Otherwise `404`.

## Quotas (soft)

| Context | maxArtifacts | maxStorageBytes |
|---------|--------------|-----------------|
| Personal | 50 | 1 GiB |
| Organization | 500 | 20 GiB |

## Current limitations

- No upload / presign / CDN delivery yet (`storageKey` often null).
- No user↔user ACL; sharing is owner + link visibility only.
