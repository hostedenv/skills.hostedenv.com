# Authoring Hostedenv skill templates

Configure the Artifacts template into an org with:

```bash
hostedenv artifacts configure
```

That upserts:

1. Organization **Artifact** `skill-hostedenv-artifacts`
2. Organization **Skill** `hostedenv-artifacts` (AI Registry body from `SKILL.md`)

`hostedenv skill` is separate — generic AI Registry management, not catalog install.

## Layout

```text
skills/<skill-name>/SKILL.md
skills/<skill-name>/reference/
```

When changing the Artifacts template metadata (slug/scopes), keep
`cli.hostedenv.com/internal/skills/catalog.go` (`Artifacts()`) in sync.
