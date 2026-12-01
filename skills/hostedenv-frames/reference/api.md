# Hostedenv Frames API reference

Base: `{HOSTEDENV_API_URL}/api`  
Auth: `Authorization: Bearer <token>` (except public GET)

Success responses return the JSON body directly. Errors:

```json
{ "error": { "code": "FORBIDDEN", "message": "…" } }
```

## Types

| Field | Values |
|-------|--------|
| `kind` | `message` \| `context` \| `result` \| `document` \| `file` \| `html` |
| `status` | `draft` \| `published` \| `archived` |
| `visibility` | `private` \| `unlisted` \| `public` |

### Frame object

| Field | Notes |
|-------|--------|
| `id` | UUID |
| `ownerUserId` | Set for personal frames; `null` for org frames |
| `organizationId` | Set for org frames; `null` for personal frames |
| `createdByUserId` | Always set (audit) |
| `name`, `slug`, `description` | |
| `kind`, `status`, `visibility` | enums above |
| `publicId` | Opaque share token |
| `currentVersion` | int (starts at `1`) |
| `storageBytes` | Total storage across versions (quota) |
| `tags` | string[] |
| `createdAt`, `updatedAt` | ISO timestamps |

### FrameVersion

| Field | Notes |
|-------|--------|
| `id`, `frameId`, `version` | |
| `storageKey` | Versioned prefix `frames/{frameId}/v{version}/` |
| `contentType`, `byteSize`, `checksum`, `notes` | |
| `createdByUserId`, `createdAt` | |

## Personal endpoints

| Method | Path | Scope / notes |
|--------|------|----------------|
| `GET` | `/frames` | List mine. Query: `q`, `kind`, `status`, `visibility` |
| `POST` | `/frames` | Create personal frame (optional initial `file`) |
| `GET` | `/frames/usage` | `{ context, frameCount, storageBytes, quotas }` |
| `GET` | `/frames/:frameId` | Get if authorized |
| `PATCH` | `/frames/:frameId` | Update if authorized |
| `DELETE` | `/frames/:frameId` | Delete frame and all S3 objects |
| `GET` | `/frames/:frameId/versions` | List versions |
| `POST` | `/frames/:frameId/versions` | Open next version (`currentVersion + 1`), optional `{ notes }` |
| `GET` | `/frames/:frameId/files` | List files in `currentVersion` (or `?version=N`) |
| `PUT` | `/frames/:frameId/files` | Upload file via JSON (`{ path, contentBase64, contentType? }`) |
| `POST` | `/frames/:frameId/files` | Create presigned S3 PUT URL (`{ path, contentType?, expiresInSeconds? }`) |
| `GET` | `/frames/:frameId/files/:path` | Download file (optional `?version=N` and `?redirect=1`) |
| `DELETE` | `/frames/:frameId/files/:path` | Delete file from `currentVersion` |

### Create body

```json
{
  "name": "string (2–160)",
  "slug": "optional-kebab",
  "description": "optional",
  "kind": "message",
  "tags": ["optional"],
  "file": {
    "path": "index.md",
    "contentBase64": "optional",
    "contentType": "text/markdown"
  }
}
```

Defaults on create: `kind=message`, `status=draft`, `visibility=private`, `currentVersion=1`.

### Update body (at least one field)

```json
{
  "name": "…",
  "slug": "…",
  "description": "…",
  "status": "published",
  "visibility": "unlisted",
  "tags": ["…"]
}
```

## Organization endpoints

Same list/create/usage/get shapes under `/organizations/:orgId/frames` (+ `/usage`, `/:frameId`). File and version operations use `/frames/:frameId/…` and authorize via the frame's owning organization.

| Action | Required scope |
|--------|----------------|
| List / get / versions / files read / usage | `frames:read` |
| Create / metadata edit / file upload & delete / new version | `frames:write` |
| `visibility` unlisted/public or `status` published | `frames:publish` |
| Delete frame | `frames:admin` |

## Public endpoint

| Method | Path | Auth |
|--------|------|------|
| `GET` | `/public/frames/:publicId` | none |

Returns a **subset** of fields when `visibility` is `unlisted` or `public` and not archived. Otherwise `404`.

## Quotas (soft)

| Context | maxFrames | maxStorageBytes |
|---------|-----------|-----------------|
| Personal | 50 | 1 GiB |
| Organization | 500 | 20 GiB |

## Current limitations

- No user↔user ACL; sharing is owner + link visibility only.
