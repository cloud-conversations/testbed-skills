# testbed-skills

Agent plugins for building and checking experiment environments on research testbeds.

| Plugin | For |
|---|---|
| [chameleon](plugins/chameleon) | Building environments on Chameleon Cloud |
| [experiment-validator](plugins/experiment-validator) | Checking that a built environment is correct |

## Install

First install what each plugin's README lists.

In Claude Code:

```
/plugin marketplace add cloud-conversations/testbed-skills
/plugin install chameleon@testbed-skills
/plugin install experiment-validator@testbed-skills
```

In Codex, add the marketplace, then install the plugins from `/plugins`:

```bash
codex plugin marketplace add cloud-conversations/testbed-skills
```

## Update

For Claude Code, run:

```bash
claude plugin marketplace update testbed-skills
```

```bash
claude plugin update chameleon@testbed-skills
```

```bash
claude plugin update experiment-validator@testbed-skills
```

Then restart Claude Code.

## Test

Install [Claude Code](https://code.claude.com), then run:

```bash
claude plugin validate --strict .
```

```bash
for plugin in plugins/*/; do claude plugin validate --strict "$plugin" && claude plugin validate --profile directory "$plugin"; done
```
