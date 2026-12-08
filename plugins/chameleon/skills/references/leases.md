# Leases

A lease reserves hardware at one site, from its start to its end. Lease times are in UTC.

| Reservation type | Reserves |
|---|---|
| `physical:host` | Bare metal hosts that match `resource_properties`, as in `["=", "$node_type", "gpu_a100_pcie"]` |
| `flavor:instance` | VMs of one flavor |
| `virtual:floatingip` | Floating IPs from a network, such as `public` |
| `network` | A VLAN or network segment |
| `device` | Edge devices at CHI@Edge |

Give each lease a name unique in the project. Boot only once the lease and its compute reservation are both ACTIVE.

Before a lease starts, you can move it. After it starts, you can change only its end. The hardware must be free for the new times. When a lease ends, Chameleon deletes its instances. Deleting a lease deletes them too.

## Length

A lease can start any time in the future. It must end before the project's allocation expires.

| Hardware | Longest lease |
|---|---|
| Bare metal | 7 days |
| VMs with GPUs | 7 days |
| Other VMs | 6 months |

Don't stack leases to get past the limit.

Extend a lease once 30% or less of it remains, by up to the longest lease for its hardware, less if you need less ([FAQ](https://chameleoncloud.org/learn/frequently-asked-questions/)).

## Blazar client

Chameleon runs its own version of Blazar, the OpenStack reservation service. Use Chameleon's own Blazar client, the `chameleon-blazarclient` package. The upstream OpenStack client lacks these features of Chameleon's client:

- Network and device reservations.
- Flavor availability over time.
- Reallocating a reserved host.
- Filtering and paging the lease list.
- The hosts, networks and devices in a lease.

The upstream package is `python-blazarclient`. Both packages install the `blazarclient` module. Only one can be installed in a Python environment.
