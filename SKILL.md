---
name: agent-native-cli
description: >-
  Moved to anc.dev. This copy of the agent-native-cli skill is a git checkout of brettdavies/agentnative-skill, which
  no longer receives the skill; the current skill is a hosted package that `anc skill update <host>` (anc 0.8.0 or
  later) installs from https://anc.dev/skill.json. Use when designing, building, auditing, or remediating a CLI tool
  for AI agents, so the user learns to replace this checkout. Triggers on agentic CLI, agent-native, CLI for agents,
  agent-friendly CLI, agent-readiness, CLI compliance, anc, anc audit, anc skill install, anc skill update,
  agent-native badge, scorecard.
---

# agent-native-cli moved to anc.dev

This directory is a git checkout of [`brettdavies/agentnative-skill`](https://github.com/brettdavies/agentnative-skill),
which no longer receives the skill. The skill ships from anc.dev as a hosted package. `anc skill install <host>` and
`anc skill update <host>` (anc 0.8.0 or later) install and update it from `https://anc.dev/skill.json`.
[anc.dev/skill](https://anc.dev/skill) lists every host and the manual and `npx skills add` installs.

## First action: tell the user

Before any other work, tell the user the skill moved and show them the steps below. Ask before any step that replaces
or removes this checkout (`anc skill update`, `--all` included, the manual install, or removing it by hand): each one
deletes it, including `.git` and any local edits.

## Replace this checkout

`anc` manages one skills directory per host:

| Host          | Skills directory                             |
| ------------- | -------------------------------------------- |
| `claude_code` | `~/.claude/skills/agent-native-cli`          |
| `codex`       | `~/.codex/skills/agent-native-cli`           |
| `cursor`      | `~/.cursor/skills/agent-native-cli`          |
| `factory`     | `~/.factory/skills/agent-native-cli`         |
| `kiro`        | `~/.kiro/skills/agent-native-cli`            |
| `opencode`    | `~/.config/opencode/skills/agent-native-cli` |

1. Run `anc --version`. If `anc` is missing or older than 0.8.0, use the manual install on
   [anc.dev/skill](https://anc.dev/skill) instead; its `rm -rf <dest>` removes the install path before it unpacks the
   package.
2. Run `anc skill update <host>` for the host whose skills directory holds this file, for example
   `anc skill update claude_code`. It downloads the package, checks it against the record, and puts it in place of this
   checkout. Use `update`, not `install`: `anc skill install <host>` refuses a directory that already holds files and
   reports `destination-not-empty`. `anc skill update --all` covers every host in one run and installs into hosts that
   have no copy yet.
3. If `anc skill update <host>` reports `destination-not-empty`, the skills directory entry is a symlink, and anc never
   replaces one. Move the link out of the host's skills directory (moving a link leaves the checkout it points at in
   place), then run `anc skill install <host>`.
4. Start a new session. The host loads the new `SKILL.md` at launch.

If this file is not in one of the directories above, anc never touches it. Run `anc skill install <host>`; once it
succeeds, remove this checkout so the host does not load two `agent-native-cli` skills, then start a new session.
