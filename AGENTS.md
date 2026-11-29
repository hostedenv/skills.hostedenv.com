# Authoring Hostedenv skill templates

Install a catalog template with:

```bash
hostedenv artifacts configure              # personal
hostedenv artifacts configure --org acme   # org (+ Skill)
hostedenv artifacts configure --org acme --team platform
```

That upserts:

1. **Artifact** `skill-hostedenv-artifacts` (always)
2. **Skill** `hostedenv-artifacts` (AI Registry body from `SKILL.md`) — only when an organization is in scope

`hostedenv skill` is separate — generic AI Registry management, not catalog install.

## Layout

```text
skills/<skill-name>/SKILL.md
skills/<skill-name>/reference/
```

When changing the Artifacts template metadata (slug/scopes), keep
`cli.hostedenv.com/internal/skills/catalog.go` (`Artifacts()`) in sync.

## Public catalog rules

- No secrets, tokens, internal URLs, or private infra details.
- Document only the public Hostedenv HTTP API (`https://hostedenv.com/api`).
- Prefer product docs links over private GitHub repositories.
