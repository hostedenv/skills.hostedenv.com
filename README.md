# skills.hostedenv.com

Canonical **SKILL.md** catalog for Hostedenv — source templates configured into
a customer organization through **Artifacts** (and mirrored as an AI Registry Skill).

## Configure Artifacts into an organization

```bash
hostedenv login
hostedenv org use acme
hostedenv artifacts configure
# optional: publish the package artifact as unlisted
hostedenv artifacts configure --publish

hostedenv artifact get skill-hostedenv-artifacts
hostedenv skill get hostedenv-artifacts
```

`hostedenv skill …` remains generic AI Registry CRUD; Artifacts setup is always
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
- CLI: [hostedenv/cli.hostedenv.com](https://github.com/hostedenv/cli.hostedenv.com)

## License

[MIT](./LICENSE)
