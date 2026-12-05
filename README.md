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
| [`frames`](./skills/frames/) | Manage **Frames** — an independent Hostedenv product for typed, versioned agent/human objects (OAuth via `https://hostedenv.com`) |

## Layout

```text
skills/
  frames/
    SKILL.md
    reference/
      auth.md
      api.md
```

See [AGENTS.md](./AGENTS.md).

## Related

- Frames product: [hostedenv.com/products/frames](https://hostedenv.com/products/frames)
- Frames library: [hostedenv.com/frames](https://hostedenv.com/frames)
- Platform: [hostedenv.com](https://hostedenv.com)
- CLI docs: [hostedenv.com/cli](https://hostedenv.com/cli)

## License

[MIT](./LICENSE)
