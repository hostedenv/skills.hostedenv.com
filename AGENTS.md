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

Prefer numbered top-level sections in `SKILL.md` (auth → model → workflows →
behavior → links). Put OAuth and endpoint tables in `reference/`.

## Public catalog rules

- No secrets, tokens, internal URLs, or private infra details.
- Do not link or name private Hostedenv repositories.
- Document the public Hostedenv HTTP API at **`https://hostedenv.com/api`**
  (fixed production host unless the skill explicitly covers local/dev).
- Prefer product docs: [hostedenv.com/cli](https://hostedenv.com/cli),
  [hostedenv.com/products/frames](https://hostedenv.com/products/frames),
  [hostedenv.com/frames](https://hostedenv.com/frames).
- Auth for interactive agents/skills/MCP: shared Hostedenv routes —
  `/auth/sign-in`, `/auth/sign-up`, `/api/auth/oauth/*`, and
  `/.well-known/oauth-protected-resource`. Do **not** document or use CLI-only
  `/cli/auth` or `/api/auth/cli/*`. Do not require the Hostedenv CLI.
  `HOSTEDENV_TOKEN` is a non-interactive fallback only — never real
  credentials in examples.
- Skills that handle auth must include an explicit **agent security** section:
  no leaking tokens/`sessionId`/passwords to chat or logs; prefer hosted
  sign-in/OAuth over pasted secrets.
- Product skills (e.g. `frames`) should state that they are **independent
  products on the Hostedenv platform**, not a generic platform admin skill.
