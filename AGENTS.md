# Authoring Hostedenv agent skills

This repository is a **public skills package** for `npx skills`.

## Install (for users)

```bash
npx skills add hostedenv/skills.hostedenv.com
```

## Layout

```text
skills/<skill-name>/SKILL.md
skills/<skill-name>/reference/
```

Each skill needs YAML frontmatter (`name`, `description`) and a clear body that
agents can follow. Keep `reference/` for API tables and longer details.

## Public catalog rules

- No secrets, tokens, internal URLs, or private infra details.
- Do not link or name private Hostedenv repositories.
- Document only the public Hostedenv HTTP API (`https://hostedenv.com/api`).
- Prefer product docs: [hostedenv.com/cli](https://hostedenv.com/cli),
  [hostedenv.com/artifacts](https://hostedenv.com/artifacts).
- Auth examples use `HOSTEDENV_TOKEN` / Bearer — never real credentials.
