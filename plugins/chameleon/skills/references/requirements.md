# Requirements

Take the requirements from the user's description, and from the artifact if the user names one. For an artifact, read its appendix, README, and any install script, Dockerfile, `environment.yml` or requirements file.

Write down:

- The GPU vendor, model, count and memory, the CPU architecture, memory, disk, and number of nodes.
- The operating system, and the CUDA or ROCm version.
- For an artifact, the commit or tag to build.
- Each install step, in order, and each step that checks the install.
- How long the experiments run.

Ask the user for anything you need that they and the artifact leave out. If two sources disagree, ask the user which to follow.
