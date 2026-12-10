# agentnative-skill

> [!IMPORTANT]
> The `agent-native-cli` skill moved to anc.dev. It ships as a hosted package that `anc skill install <host>` and
> `anc skill update <host>` (anc 0.8.0 or later) install and update from `https://anc.dev/skill.json`. See
> [anc.dev/skill](https://anc.dev/skill). This repository no longer receives the skill.

## Install the skill

```bash
anc skill install claude_code   # also: codex, cursor, factory, kiro, opencode, or --all
```

[anc.dev/skill](https://anc.dev/skill) lists every host. For a host `anc` does not map, or an `anc` older than 0.8.0, it
documents a manual download-and-verify install, and it also gives an `npx skills add` line.

## Replace a checkout of this repository

A `git pull` in a skills directory that holds a clone of this repository brings in a [`SKILL.md`](./SKILL.md) that tells
the agent the skill moved. Replace the checkout with the hosted package:

```bash
anc skill update claude_code    # the host whose skills directory holds the checkout
```

`anc skill update` needs anc 0.8.0 or later. It puts the package in place of the checkout and deletes the checkout,
`.git` and local edits included. `anc skill install` refuses a directory that already holds files and reports
`destination-not-empty`. With an older `anc`, use the manual install on [anc.dev/skill](https://anc.dev/skill).

## Where to file issues

- Skill issues: [`brettdavies/agentnative-site`](https://github.com/brettdavies/agentnative-site), which holds the
  skill package under `skill/agent-native-cli/`.
- `anc` bugs or feature requests: [`brettdavies/agentnative-cli`](https://github.com/brettdavies/agentnative-cli).
- Spec questions or principle proposals: [`brettdavies/agentnative`](https://github.com/brettdavies/agentnative).

## License

Dual-licensed under either of:

- MIT: see [`LICENSE-MIT`](./LICENSE-MIT)
- Apache License, Version 2.0: see [`LICENSE-APACHE`](./LICENSE-APACHE)

at your option. Matches the licensing on `agentnative-cli` so producers can adapt the skill's content into their own
tooling without re-licensing friction.

Vendored spec content under `spec/` is CC BY 4.0 (upstream from
[`brettdavies/agentnative`](https://github.com/brettdavies/agentnative)); attribution is in
[`spec/README.md`](./spec/README.md).
