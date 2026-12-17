# Choosing hardware

## Bare metal or a VM

Propose a VM if a flavor has the GPUs, CPUs and memory, and the experiment needs none of these:

- A GPU model or count no flavor has.
- An ARM CPU.
- A custom kernel, kernel modules, BIOS settings, or hardware counters.
- InfiniBand or other special network hardware.
- A whole machine to itself, such as for performance measurements.
- A specific request for bare metal.

Propose bare metal otherwise. If the user or the authors named one, propose that. Tell the user why you chose it, and that they can pick the other.

## GPUs

Match the GPU vendor, model and count. A node type's `gpu_count` is per node. If no node type has enough GPUs, ask the user whether to use more nodes or fewer GPUs.

## Retiring sites

Follow the retiring-site notes in `sites.md`. A lease at KVM@TACC must end by 2027-01-15.
