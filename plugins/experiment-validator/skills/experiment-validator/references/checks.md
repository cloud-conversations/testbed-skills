# Writing checks

## What to check

Give every requirement a check, even one the hardware already meets. Requirements come from the user's description, the artifact's appendix and README, and its install steps.

Check only what the user or the artifact asks for. Never add a check for a value nobody named.

If no kind can check a requirement, write a `command` check for it. If nothing can check it, tell the user which requirement goes unchecked.

## Expected values

Write each expected value in the form the host reports.

| Requirement | Kind | Expect |
|---|---|---|
| Ubuntu 24.04 | `os_release` | `{ prefix = "Ubuntu 24.04" }`. The image `CC-Ubuntu24.04` boots Ubuntu 24.04. |
| An x86 CPU | `cpu_arch` | `{ eq = "x86_64" }` |
| An ARM CPU | `cpu_arch` | `{ eq = "aarch64" }` or possibly `arm64` |
| At least 128 GB of memory | `mem_gb` | `{ gte = 128 }` |
| At least 500 GB of disk | `disk_gb` | `{ gte = 500 }` |
| A GPU model, as in A100 | `gpu_model` | `{ contains = "A100" }` |
| A GPU count | `gpu_count` | `{ gte = 4 }`, or `eq` for an exact count |
| The NVIDIA driver sees every GPU | `nvidia_smi` | `{ gpus = 4 }` |
| The AMD driver sees every GPU | `rocm_smi` | `{ gpus = 2 }` |
| A Python package version | `pip_package` | `{ version_gte = "2.3" }`, or `version_eq` for an exact version |
| A CUDA version | `command` | `run = "nvcc --version"`, `{ contains = "release 12.6" }` |
| The artifact is at a commit | `git_head` | `{ prefix = "<commit>" }` |
| A build output exists | `path` | `{ kind = "file" }` |
| A service is up | `port_listening` | `{ eq = true }` |

Check the GPU model only if a model is asked for, and the GPU count only if a count is asked for. Check both if both are asked for.

Expect the value asked for, not the hardware's full size. A host can report a little less memory than its catalog entry, but let the user know if there is a slight mismatch.

Check a Python package with the interpreter the experiment uses. Set the `python` setting to it, as in `/home/cc/venv/bin/python`.

Checks run in a login shell from `cc`'s home folder.

## Ids, stages and descriptions

Name each check after what it checks, as in `fastattn-cloned` or `torch-version`. The id is the only thing that tells two artifacts' checks apart in the output.

Use the `env_setup` stage for the host and its software, and `artifact_build` for what the artifact's own steps build.

Write the description as one sentence that states the requirement, as in `PyTorch 2.3 or later is installed`.

## Where each value came from

Note the source of each expected value:

| Source | Means |
|---|---|
| The user | The user named it |
| The artifact | A file in the artifact names it. Name the file. |
| Inferred | Nobody named it, and you chose it |

## When a check fails

Compare the expected and measured values.

Fix the host if it differs from what was asked for.

Fix the check if the host was built as asked. Rewrite a check whose expected value is in a form the host never reports, as in `x86` for `x86_64`. Drop a check for something the user didn't ask for. Let the user know about any discrepancies and what, if anything, was done to resolve them.
