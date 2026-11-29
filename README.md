# skills.hostedenv.com

Canonical **SKILL.md** catalog for [Hostedenv](https://hostedenv.com) — agent
skills for the open [skills](https://skills.sh/) ecosystem (Cursor, Claude Code,
and other compatible agents).

## Install

```bash
npx skills add hostedenv/skills.hostedenv.com
```

The Skills CLI asks which agents should receive the skill (or pass
`--agent` / `--all`).

```bash
# List skills in this repo without installing
npx skills add hostedenv/skills.hostedenv.com --list

# Install for every detected agent, non-interactive
npx skills add hostedenv/skills.hostedenv.com --all

# Update later
npx skills update
```

Browse the ecosystem at [skills.sh](https://skills.sh/).

## Catalog

| Skill | Description |
|-------|-------------|
| [`hostedenv-artifacts`](./skills/hostedenv-artifacts/) | Manage Hostedenv Artifacts via the control-plane API |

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
