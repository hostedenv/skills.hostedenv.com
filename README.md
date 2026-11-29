# skills.hostedenv.com

Canonical **SKILL.md** catalog for [Hostedenv](https://hostedenv.com) — source
templates installed via the Hostedenv CLI into a personal, organization, or
team scope (Artifact package + optional AI Registry Skill).

## Install the Artifacts skill

```bash
hostedenv login

# Personal (Artifact only — no org required)
hostedenv artifacts configure

# Organization (Artifact + AI Registry Skill)
hostedenv artifacts configure --org acme

# Organization + team
hostedenv artifacts configure --org acme --team platform

# Optional: publish the package artifact as unlisted
hostedenv artifacts configure --publish
```

`hostedenv skill …` remains generic AI Registry CRUD; catalog install is always
under `hostedenv artifacts configure`.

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

See [AGENTS.md](./AGENTS.md).

## Related

- Product Artifacts: [hostedenv.com/artifacts](https://hostedenv.com/artifacts)
- Product Skills: [hostedenv.com/ai/skills](https://hostedenv.com/ai/skills)
- CLI docs: [hostedenv.com/cli](https://hostedenv.com/cli)

## License

[MIT](./LICENSE)
