# chameleon

Skills for building experiment environments on [Chameleon Cloud](https://www.chameleoncloud.org) and choosing their hardware. Your agent uses your Chameleon login and reserves hardware in your project.

## Before you start

- Install [uv](https://docs.astral.sh/uv/).
- Set up your Chameleon login with [ccauth](https://github.com/ChameleonCloud/ccauth).

## Install

In Claude Code:

```
/plugin marketplace add cloud-conversations/testbed-skills
/plugin install chameleon@testbed-skills
```

In Codex, add the marketplace, then install `chameleon` from `/plugins`:

```bash
codex plugin marketplace add cloud-conversations/testbed-skills
```

For another agent, copy the folders in `plugins/chameleon/skills/` into the agent's skills folder.

## Update

For Claude Code, run:

```bash
claude plugin marketplace update testbed-skills
```

```bash
claude plugin update chameleon@testbed-skills
```

Then restart Claude Code.
