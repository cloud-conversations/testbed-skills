---
name: experiment-validator
description: Check that an experiment environment matches what the user or an artifact asks for. Write the checks to rubric.toml and run them on the host with experiment-validator. Use when the user asks to check an environment, or whether a host is set up correctly.
---

# Check an experiment environment

Check a host only when the user asks. If they haven't, ask before you write or run any checks.

The rules for writing checks are in `references/checks.md`. Read it first.

Every setting, kind and comparator is in experiment-validator's rubric reference:

```bash
curl -s https://raw.githubusercontent.com/cloud-conversations/experiment-validator/main/docs/rubric.md
```

## 1. Gather the requirements

Take the requirements and install steps from the skill that built the host, if one did. Otherwise take them from the user's description, and from the artifact if the user names one. For an artifact, read its appendix, README and install steps.

Get the host to check, as `user@address`. It must run Linux with bash, and take an SSH key login.

Run experiment-validator on the host itself, over SSH. Write the SSH options out in each command.

If the host is behind a bastion, get the bastion as `user@address` too. Connect to the bastion first with the same options. Then add `-J <bastion>` to every ssh and scp command for the host.

## 2. Install uv on the host

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@192.0.2.10 'bash -lc "command -v uvx || curl -LsSf https://astral.sh/uv/install.sh | sh"'
```

## 3. Run the default checks

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@192.0.2.10 'bash -lc "uvx --from git+https://github.com/cloud-conversations/experiment-validator experiment-validator"'
```

The measured values show the form the host reports each value in.

## 4. Write `rubric.toml`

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

## 5. Show the checks

Show the user each check's id, what it checks, its expected value, and where the value came from. Name any requirement no check covers. Ask about each value you chose and each check that is unclear. Change the rubric to match their answers.

## 6. Run the checks

Copy the rubric to the host, then run it there:

```bash
scp -o BatchMode=yes -o StrictHostKeyChecking=accept-new rubric.toml cc@192.0.2.10:rubric.toml
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@192.0.2.10 'bash -lc "uvx --from git+https://github.com/cloud-conversations/experiment-validator experiment-validator --rubric rubric.toml"'
```

| Exit code | Next |
|---|---|
| 0 | Every check passed. Report that. |
| 1 | A check failed. Go to step 7. |
| 2 | Fix the rubric error it prints. If the probe timed out, raise `--timeout`. |
| 255 | SSH failed. Check the address and the key. |

Add `--json` to read the results as JSON.

## 7. Report the failures

For each failed check, give the user its expected and measured values, and say whether the host or the check is wrong. Follow `references/checks.md`.

Offer a fix for each: the install step that fixes the host, or the rewritten check. Ask before you change the host or a check the user agreed to. Then run the checks again.
