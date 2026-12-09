# experiment-validator

A skill for checking that an experiment environment is correct, on any Linux host. Your agent writes the checks to `rubric.toml` in your working folder and runs them with [experiment-validator](https://github.com/cloud-conversations/experiment-validator).

## Before you start

- Install [uv](https://docs.astral.sh/uv/).

## Install

In Claude Code:

```
/plugin marketplace add cloud-conversations/testbed-skills
/plugin install experiment-validator@testbed-skills
```

In Codex, add the marketplace, then install `experiment-validator` from `/plugins`:

```bash
codex plugin marketplace add cloud-conversations/testbed-skills
```

For another agent, copy `plugins/experiment-validator/skills/experiment-validator/` into the agent's skills folder.
