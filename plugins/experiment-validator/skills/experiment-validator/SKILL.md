---
name: experiment-validator
description: Check that an experiment environment matches what the user or an artifact asks for. Write the checks to rubric.toml and run them on the host with experiment-validator. Use after building an environment, or when the user asks whether a host is set up correctly.
---

# Check an experiment environment

The rules for writing checks are in `references/checks.md`. Read it first.

Every setting, kind and comparator is in experiment-validator's rubric reference:

```bash
curl -s https://raw.githubusercontent.com/cloud-conversations/experiment-validator/main/docs/rubric.md
```

## 1. Gather the requirements

Take the requirements and install steps from the skill that built the host, if one did. Otherwise take them from the user's description, and from the artifact if the user names one. For an artifact, read its appendix, README and install steps.

Get the host to check, as `user@address`. It must run Linux with bash, and take an SSH key login.

## 2. Run the default checks

```bash
uvx --from git+https://github.com/cloud-conversations/experiment-validator experiment-validator --host cc@192.0.2.10
```

The measured values show the form the host reports each value in.

## 3. Write `rubric.toml`

Write `rubric.toml` in the folder the user works in. Follow `references/checks.md`. Each check looks like this:

```toml
[[checks]]
id = "torch-version"
stage = "env_setup"
description = "PyTorch 2.3 or later is installed"
kind = "pip_package"
target = "torch"
expect = { version_gte = "2.3" }
```

## 4. Show the checks

Show the user each check's id, what it checks, its expected value, and where the value came from. Name any requirement no check covers. Ask about each value you chose and each check that is unclear. Change the rubric to match their answers.

## 5. Run the checks

```bash
uvx --from git+https://github.com/cloud-conversations/experiment-validator experiment-validator --host cc@192.0.2.10 --rubric rubric.toml
```

| Exit code | Next |
|---|---|
| 0 | Every check passed. Report that. |
| 1 | A check failed. Go to step 6. |
| 2 | Fix the rubric error it prints. If the probe timed out, raise `--timeout`. |

Add `--json` to read the results as JSON.

## 6. Report the failures

For each failed check, give the user its expected and measured values, and say whether the host or the check is wrong. Follow `references/checks.md`.

Offer a fix for each: the install step that fixes the host, or the rewritten check. Ask before you change the host or a check the user agreed to. Then run the checks again.
