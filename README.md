# skills.hostedenv.com

Public **Agent Skills** catalog for [Hostedenv](https://hostedenv.com) — packages you install into Cursor, Claude Code, Codex, and other agents via [`npx skills`](https://skills.sh/).

> **Not** the in-product **Skills** feature (AI Registry) inside Hostedenv. That product stores org-governed skill records for your workspace. This repository is the open catalog of reusable agent playbooks we share with users and customers.

## Install

### Via Hostedenv CLI (recommended)

```bash
hostedenv login
hostedenv skills setup artifacts
hostedenv skills doctor
```

`setup` installs the skill and points agents at your CLI session
(`~/.config/hostedenv/credentials.json`). Optional shell exports:

```bash
eval "$(hostedenv skills env)"
```

### Via npx skills

```bash
npx skills add hostedenv/skills.hostedenv.com --list
npx skills add hostedenv/skills.hostedenv.com --skill hostedenv-artifacts -g
npx skills add hostedenv/skills.hostedenv.com --all -g
```

Ask your agent things like: *“cria um artifact pessoal na Hostedenv chamado Release notes”* or *“lista meus artifacts e publica o X como unlisted”*.

## Catalog

| Skill | Description |
|-------|-------------|
| [`hostedenv-artifacts`](./skills/hostedenv-artifacts/) | Create, list, update, publish, and delete Hostedenv Artifacts (personal XOR org) via the HTTP API |

## Layout

```text
skills/
  hostedenv-artifacts/
    SKILL.md
    reference/api.md
```

See [AGENTS.md](./AGENTS.md) for authoring conventions.

## Related

- Product: [hostedenv.com/artifacts](https://hostedenv.com/artifacts)
- Control plane: [hostedenv/hostedenv.com](https://github.com/hostedenv/hostedenv.com)
- CLI: [hostedenv/cli.hostedenv.com](https://github.com/hostedenv/cli.hostedenv.com)

## License

[MIT](./LICENSE)
