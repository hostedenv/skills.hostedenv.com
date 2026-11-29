# skills.hostedenv.com

Canonical **SKILL.md** catalog for Hostedenv — source templates that get
configured into a customer organization through the **Skills** feature, backed
by the **Artifacts** resource.

> This is **not** a replacement for the in-product Skills UI/API, and it is
> **not** installed via `npx skills` for Hostedenv control-plane use. Use the
> Hostedenv CLI to configure templates into your org.

## Configure into an organization

```bash
hostedenv login
hostedenv org use acme

# Creates/updates:
#   Artifact  skill-hostedenv-artifacts  (org-owned package)
#   Skill     hostedenv-artifacts        (AI Registry, content from this repo)
hostedenv skill configure artifacts
hostedenv skill get hostedenv-artifacts
hostedenv artifact get skill-hostedenv-artifacts
```

Agents and humans then use the org Skill (and Artifacts API) under that tenant.

## Catalog

| Template | Artifact slug | Skill slug | Description |
|----------|---------------|------------|-------------|
| [`hostedenv-artifacts`](./skills/hostedenv-artifacts/) | `skill-hostedenv-artifacts` | `hostedenv-artifacts` | Manage Hostedenv Artifacts via the control-plane API |

## Layout

```text
skills/
  hostedenv-artifacts/
    SKILL.md
    reference/api.md
```

See [AGENTS.md](./AGENTS.md) for authoring conventions.

## Related

- Product Artifacts: [hostedenv.com/artifacts](https://hostedenv.com/artifacts)
- Product Skills: [hostedenv.com/ai/skills](https://hostedenv.com/ai/skills)
- CLI: [hostedenv/cli.hostedenv.com](https://github.com/hostedenv/cli.hostedenv.com)
- Control plane: [hostedenv/hostedenv.com](https://github.com/hostedenv/hostedenv.com)

## License

[MIT](./LICENSE)
