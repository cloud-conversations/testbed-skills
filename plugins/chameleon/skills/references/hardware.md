# Hardware

A bare metal lease reserves a whole machine of one node type, such as `gpu_a100_pcie` or `compute_cascadelake_r`. A VM lease reserves one or more VMs of one flavor.

Each site's node catalog lists its node types, with each node's CPUs, memory, disks and GPUs. Each site's flavor list gives each flavor's vCPUs, memory, disk and GPUs.

## VM flavors

| Name | GPUs |
|---|---|
| `m1.<size>`, as in `m1.large` | None |
| `g1.<gpu>.pci.<count>`, as in `g1.h100.pci.4` | That many whole GPUs, passed through |
| `g1.<gpu>.vgpu.<profile>`, as in `g1.h100.vgpu.1g.12gb` | One MIG slice of a GPU |

Match a size exactly. `large` is `m1.large`, not `m1.xlarge`.

Boot a MIG flavor from `CC-Ubuntu24.04-CUDA-VGPU`.
