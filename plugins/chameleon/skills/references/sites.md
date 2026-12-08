# Sites

| Site | ID | Hardware | Notes |
|---|---|---|---|
| CHI@UC | `uc` | Bare metal | |
| CHI@TACC | `tacc` | Bare metal, and VMs without GPUs | |
| CHI@NCAR | `ncar` | Bare metal | |
| CHI@NU | `nu` | Bare metal | |
| CHI@NRP | `nrp` | Bare metal | |
| KVM@TACC | `kvm` | VMs, with and without GPUs | Retires on 2027-01-15. No KVM@TACC lease may end after that date. Suggest CHI@TACC to the user, unless the flavor is only at KVM@TACC. |
| CHI@Edge | `edge` | Edge devices | Runs containers, not instances |

Chameleon's public site index at `https://api.chameleoncloud.org/sites` lists the current sites, with each site's ID, name, class and `web` address.

Each site is a separate OpenStack cloud. A lease, instance, image, keypair or floating IP belongs to one site.

## Login

Each site has its own Keystone. Log in from the command line with the project and these settings.

| Setting | Value |
|---|---|
| Keystone address | Port 5000 of the site's `web` address, as in `https://chi.uc.chameleoncloud.org:5000/v3` |
| Identity provider | `chameleon` |
| Protocol | `openid` |
| Project domain | `chameleon` |

A project has a different ID at each site. Hardware at every site spends the same project allocation.
