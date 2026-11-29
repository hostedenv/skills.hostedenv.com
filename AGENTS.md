# Authoring Hostedenv skills

This repository is the **public catalog** of Agent Skills for Hostedenv customers and agents.

It is **not** the in-product “Skills” feature inside [hostedenv.com](https://hostedenv.com) (AI Registry). That product stores org-governed skill records. This repo ships installable `SKILL.md` packages via [`npx skills`](https://skills.sh/).

## Layout

```text
skills/<skill-name>/SKILL.md     # required entry
skills/<skill-name>/reference/   # optional deep docs (load on demand)
skills/<skill-name>/scripts/     # optional helpers
```

Do **not** add a root `SKILL.md` — it shadows discovery of `skills/`.

## Conventions

- `name` in frontmatter: kebab-case, prefer `hostedenv-<domain>` (e.g. `hostedenv-artifacts`).
- `description`: third person, WHAT + WHEN, concrete trigger phrases.
- Keep `SKILL.md` short; put API tables and long examples in `reference/`.
- Prefer Hostedenv HTTP API (`https://hostedenv.com/api/...`) with `Authorization: Bearer <token>`.
- Document env vars: `HOSTEDENV_API_URL` (default production), `HOSTEDENV_TOKEN` (Bearer).
- Never commit secrets or real API keys.
- Portuguese or English is fine; prefer English for skill bodies (wider agent tooling), Portuguese OK in README for Brazilian audience.

## Install locally while authoring

```bash
# Hostedenv CLI (preferred for end users)
hostedenv skills setup artifacts

# Direct skills CLI
npx skills add ./skills/hostedenv-artifacts -g --yes
npx skills add hostedenv/skills.hostedenv.com --skill hostedenv-artifacts -g
```

When the Hostedenv CLI catalog (`internal/skills/catalog.go`) gains a skill,
add a matching entry there so `hostedenv skills list|install` stays in sync.
