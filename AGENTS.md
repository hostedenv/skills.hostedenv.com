# Authoring Hostedenv skill templates

This repository holds **canonical SKILL.md templates**. They are configured into
customer orgs with:

```bash
hostedenv skill configure <template>
```

That command:

1. Upserts an organization **Artifact** (`skill-<name>`)
2. Upserts an organization **Skill** (AI Registry) with `content` from `SKILL.md`

Keep this distinct from Cursor/`npx skills` personal installs — Hostedenv’s
source of truth for tenants is the Skills feature + Artifacts.

## Layout

```text
skills/<skill-name>/SKILL.md
skills/<skill-name>/reference/   # optional
```

## Conventions

- Frontmatter `name` matches folder / CLI template id (`hostedenv-artifacts`).
- Body after frontmatter becomes Skill `content` in the AI Registry.
- When adding a template, also register it in the CLI catalog:
  `cli.hostedenv.com/internal/skills/catalog.go`.
