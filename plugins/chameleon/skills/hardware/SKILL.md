---
name: hardware
description: Choose Chameleon Cloud hardware for an experiment. Find the node types and VM flavors with the GPUs, CPUs and memory it needs, check when they are free, and propose a site and lease times. Use when the user asks what hardware Chameleon has, or when an experiment needs a node type or flavor.
---

# Choose hardware on Chameleon

Facts about Chameleon are in `../references/`. Read `sites.md`, `hardware.md` and `leases.md` first.

Start every shell with this line. Take `<version>` from `version` in `../../.claude-plugin/plugin.json`. If that file is missing, leave out `/<version>`. Put your own name in the brackets, as in `claude`:

```bash
export CHAMELEON_USER_AGENT="testbed-skills-chameleon/<version> (claude)"
```

Pass `-A "$CHAMELEON_USER_AGENT"` to every `curl` to Chameleon.

Take the requirements from the user's description, and from the artifact if the user names one. For an artifact, read the hardware its appendix or README lists. Write down the GPU vendor, model, count and memory, the CPU architecture, memory, disk, number of nodes, and how long the experiments run. If two sources disagree, or something that decides the choice is missing, ask the user.

## 1. Find node types and flavors

Chameleon publishes its hardware and its free times without a login. The API is documented at `https://api.chameleoncloud.org/docs`.

| Data | Address |
|---|---|
| Sites | `https://api.chameleoncloud.org/sites` |
| Nodes at every site, by hardware and free window | `https://api.chameleoncloud.org/nodes/search` |
| One node's reservations | `https://api.chameleoncloud.org/sites/<site>/clusters/chameleon/nodes/<uid>/availability` |
| VM flavors at one site | `https://api.chameleoncloud.org/sites/<site>/flavors` |
| How many VMs of a flavor are free over time | `https://api.chameleoncloud.org/sites/<site>/flavors/<flavor>/availability` |

Filter on the server, then reduce each result to the fields you need with `jq`. Never read the raw output. A search for every GPU node is over 150 KB.

`/nodes/search` takes these filters:

| Filter | Value |
|---|---|
| `site_id` | A site ID, as in `uc` |
| `node_type` | A node type, as in `gpu_a100_pcie` |
| `arch` | `x86_64` or `aarch64` |
| `gpu`, `infiniband` | `true` or `false` |
| `min_ram` | Bytes, as in `137438953472` for 128 GiB |
| `start`, `end` | The lease window in UTC, as in `2026-12-12T00:00:00Z`. Returns only nodes free for all of it. |
| `limit`, `offset` | At most 500 nodes per page |

Count the nodes of each kind that are free for the lease:

```bash
curl -s -A "$CHAMELEON_USER_AGENT" 'https://api.chameleoncloud.org/nodes/search?gpu=true&arch=x86_64&start=2026-12-12T00:00:00Z&end=2026-12-13T00:00:00Z' \
  | jq -r '.items[] | select(.availability != "maintenance")
      | [.site_id, .node_type, .lease_mode, .gpu.gpu_model, .gpu.gpu_count, (.main_memory.ram_size / 1073741824 | floor)]
      | @tsv' \
  | sort | uniq -c
```

Each line gives the node count, site, node type, lease mode, GPU model, GPUs per node, and memory in GiB. For another field, add it to the list:

| Field | Holds |
|---|---|
| `uid` | The node's ID |
| `lease_mode` | `flavor` if the node hosts VMs |
| `gpu.gpu_vendor`, `gpu.gpu_model`, `gpu.gpu_count` | Its GPUs, as in `GA100 [A100 PCIe 80GB]` |
| `architecture.platform_type` | `x86_64` or `aarch64` |
| `processor.model` | The CPU |
| `main_memory.ram_size`, `storage_devices` | Memory and disks, in bytes |
| `availability`, `availability_until` | `available`, `reserved` until a time, `maintenance` or `unknown` |

The nodes of one node type can differ. Check every node you might get.

The search also lists the nodes that host VMs. Their `lease_mode` is `flavor`, as for KVM@TACC's `gpu_h100`. Reach their GPUs through that site's VM flavors, such as `g1.h100.pci.4`. Never propose them as bare metal.

Only CHI@TACC and KVM@TACC list VM flavors:

```bash
curl -s -A "$CHAMELEON_USER_AGENT" https://api.chameleoncloud.org/sites/kvm/flavors \
  | jq -r '.items[] | [.name, .vcpus, (.ram_size / 1073741824 | floor), (.disk_size / 1073741824 | floor), (.gpu.gpu_count // 0)] | @tsv'
```

Each line gives the flavor, vCPUs, memory and disk in GiB, and GPUs.

## 2. Choose bare metal or a VM

Propose a VM if a flavor has the GPUs, CPUs and memory, and the experiment needs none of these:

- A GPU model or count no flavor has.
- An ARM CPU.
- A custom kernel, kernel modules, BIOS settings, or hardware counters.
- InfiniBand or other special network hardware.
- A whole machine to itself, such as for performance measurements.
- A specific request for bare metal.

Propose bare metal otherwise. If the user or the authors named one, propose that. Tell the user why you chose it, and that they can pick the other.

Match the GPU vendor, model and count. A node type's `gpu_count` is per node. If no node type has enough GPUs, ask the user whether to use more nodes or fewer GPUs.

Follow the retiring-site notes in `sites.md`. A lease at KVM@TACC must end by 2027-01-15.

## 3. Check when it is free

Search with the lease's `start` and `end` to count the nodes free for all of it. If too few are free, read each node's reservations, using its `uid`:

```bash
curl -s -A "$CHAMELEON_USER_AGENT" https://api.chameleoncloud.org/sites/uc/clusters/chameleon/nodes/<uid>/availability \
  | jq -r '.reservations[] | "\(.start) \(.end)"'
```

Times are UTC. Find the earliest start when enough nodes are free for the whole lease, within the limits in `leases.md`.

For a VM flavor, give the window:

```bash
curl -s -A "$CHAMELEON_USER_AGENT" 'https://api.chameleoncloud.org/sites/kvm/flavors/g1.h100.pci.1/availability?start_date=2026-12-09T00:00:00Z&end_date=2026-12-16T00:00:00Z' \
  | jq -r '.availability[] | "\(.start) \(.end) \(.available)"'
```

Each line gives a span of time and how many VMs of the flavor are free in it.

## 4. Propose

Show the user the site, bare metal node type or VM flavor, its GPUs, CPUs and memory, the node count, and the earliest start and end in UTC. Say what differs from the requirements. Wait for their yes.

If nothing matches, name the closest node types and flavors, and what each lacks. Never change the hardware without asking.
