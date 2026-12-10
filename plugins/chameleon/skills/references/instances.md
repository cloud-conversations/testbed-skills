# Instances

| Setting | Value |
|---|---|
| Login user | `cc` |
| Login | SSH key only. Keypairs are per site. |
| Open ports | Bare metal: SSH on port 22, and the image's firewall blocks the rest. VMs: the ports the security group admits. |
| Network to boot on | `sharednet1` |
| Network for floating IPs | `public` |
| Flavor for a reserved bare metal host | `baremetal` |

## Bare metal

Reserve a host by node type in a lease. Boot it with the `baremetal` flavor, and pass the lease's host reservation as the `reservation` scheduler hint. Bare metal instances have no security groups.

Open other ports in firewalld with a permanent rule. A change without one is lost on reboot.

Allow up to 30 minutes for the lease to go ACTIVE after it starts. Allow up to 40 minutes for the instance to go ACTIVE after boot.

## VMs

Reserve a flavor by its ID in a lease. The lease creates a reserved flavor. Boot the VM with that flavor. Reserved flavors carry an extra spec starting with `resources:CUSTOM_RESERVATION_`. Leave them out when choosing a flavor.

A VM needs a security group that admits TCP port 22. Add a rule for each other port the experiment serves.

Allow up to 10 minutes for the lease to go ACTIVE after it starts. Allow up to 15 minutes for the instance to go ACTIVE after boot.

## Floating IPs

Reserve a floating IP in the lease with the host or flavor. If no floating IP is free, the lease fails with an error naming a floating IP. Make the lease again without one, and allocate a floating IP from `public` ad-hoc pool after boot.

Chameleon releases a floating IP reserved in the lease when the lease ends. Delete a floating IP you allocated at teardown.

## Bastion

[endoflife.date](https://endoflife.date) lists when each OS release stops getting security updates. Its products are `ubuntu` and `centos-stream`. A release with `isEol` true gets none.

Give a host whose OS gets no security updates no floating IP. Reach it through a bastion at the same site, on `sharednet1`:

- Use the smallest VM flavor as the bastion if the site has VMs (`sites.md`). Otherwise use a bare metal node type with no GPU.
- Boot the bastion from a supported image, and give it the floating IP.
- On the host, accept SSH only from the bastion's fixed IP. For bare metal, use a firewalld rule. For a VM, use a security group rule with the bastion's fixed IP as the remote IP.

## After boot

SSH may refuse connections for a few minutes after the instance goes ACTIVE. cloud-init holds the package manager lock until it finishes. Wait for it, then try again.
