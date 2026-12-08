# Images

Images are named `CC-<Distro><Version>`, as in `CC-Ubuntu24.04`. A suffix names an architecture or accelerator, as in `CC-Ubuntu24.04-CUDA`. Choose the most specific image that suits the node type or flavor. Use the base image when no suffix suits it. Prefer images with the `chameleon-supported` property set to true.

| Image | Sites | Adds to the base image |
|---|---|---|
| `CC-Ubuntu26.04` | CHI@TACC, CHI@UC, KVM@TACC, CHI@NCAR | |
| `CC-Ubuntu26.04-ARM64` | CHI@TACC, CHI@NCAR | |
| `CC-Ubuntu26.04-CUDA13` | CHI@TACC, CHI@UC, KVM@TACC | NVIDIA open driver and CUDA 13. Turing or newer GPUs only, so not the M40, P100 or V100. |
| `CC-Ubuntu26.04-CUDA13-ARM64` | CHI@NCAR | The same, for ARM |
| `CC-Ubuntu24.04` | CHI@TACC, CHI@UC, KVM@TACC, CHI@NCAR | |
| `CC-Ubuntu24.04-ARM64` | CHI@TACC, CHI@NCAR | |
| `CC-Ubuntu24.04-CUDA` | CHI@TACC, CHI@UC, KVM@TACC | NVIDIA driver and CUDA 12 |
| `CC-Ubuntu24.04-CUDA-ARM64` | CHI@NCAR | NVIDIA open driver and CUDA 12, for the GH200 nodes |
| `CC-Ubuntu24.04-CUDA-VGPU` | KVM@TACC | NVIDIA's vGPU guest driver and license, for `g1.h100.vgpu.1g.12gb` |
| `CC-Ubuntu24.04-ROCm` | CHI@TACC | ROCm core, `rocm-smi` and the HWE kernel. Install the AMD GPU driver yourself. |
| `CC-Ubuntu22.04` | CHI@TACC, CHI@UC, KVM@TACC, CHI@NCAR | |
| `CC-Ubuntu22.04-ARM64` | CHI@TACC, CHI@NCAR | |
| `CC-Ubuntu22.04-CUDA` | CHI@TACC, CHI@UC, KVM@TACC | NVIDIA driver and CUDA 12 |
| `CC-CentOS10-Stream` | CHI@TACC, CHI@UC, KVM@TACC, CHI@NCAR | x86_64 only, Haswell or newer |
| `CC-CentOS9-Stream` | CHI@TACC, CHI@UC, KVM@TACC, CHI@NCAR | x86_64 only |

Each site's image list shows the images it has now. Chameleon stops supporting the Ubuntu 22.04 and CentOS 9 Stream images in May 2027.

No CUDA image supports the K80. ARM images boot only on bare metal. CHI@UC has no ARM nodes.

## Every image

| Item | Value |
|---|---|
| Login user | `cc`, with passwordless `sudo` and no password |
| SSH keys | At boot, `cc`'s authorized keys get the keypair named at boot and every keypair in your account |
| Password and root SSH login | Off |
| Firewall | firewalld, allowing only SSH on port 22 for bare metal. Security groups for VMs. |
| Packages | `git`, `jq` and `nfs-common` (`nfs-utils` on CentOS), and `build-essential` on Ubuntu |
| Python | The distribution's `python3`: 3.10 on Ubuntu 22.04, 3.12 on 24.04, 3.14 on 26.04, 3.9 on CentOS 9 Stream, 3.12 on CentOS 10 Stream |
| Docker | Not installed |
| OpenStack clients | Installed, with Chameleon's Blazar client. No login at boot. |

Chameleon lists supported images at `https://chameleoncloud.readthedocs.io/en/latest/technical/images/index.html`.
