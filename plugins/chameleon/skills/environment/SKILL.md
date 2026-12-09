---
name: environment
description: Build an experiment environment on Chameleon Cloud from the user's description or an artifact repository. Reserve hardware, boot an image, and install the software. Use when the user asks to set up an environment, reproduce an experiment, or evaluate an artifact on Chameleon.
---

# Build an experiment environment on Chameleon

Facts about Chameleon are in `../references/`. Read the file a step names before you run it.

Every lease spends the user's allocation. Get the user's yes on the hardware, image and lease times before you create a lease.

Follow the user's instructions and, for an artifact, the authors' steps. Ask the user before you depart from either.

## 1. Install the clients

Install the OpenStack client, Chameleon's Blazar client and ccauth into one Python environment:

```bash
uv venv --allow-existing ~/.venvs/chameleon
uv pip install --python ~/.venvs/chameleon python-openstackclient chameleon-blazarclient chameleon-ccauth
```

Start every shell with this line, using the ID of the site you build at (`sites.md`) -- tacc is just an example:

```bash
export PATH="$HOME/.venvs/chameleon/bin:$PATH" OS_CLOUD=tacc
```

## 2. Check the login

```bash
openstack token issue -f value -c project_id
```

If it fails, ask the user to run this and approve the login in their browser:

```bash
ccauth discover-projects
```

Then ask them to run the `ccauth clouds-yaml` command it prints for their project. It writes a login for each site, named by site ID.

## 3. Gather the requirements

Take the requirements from the user's description, and from the artifact if the user names one. For an artifact, read its appendix, README, and any install script, Dockerfile, `environment.yml` or requirements file.

Write down:

- The GPU vendor, model, count and memory, the CPU architecture, memory, disk, and number of nodes.
- The operating system, and the CUDA or ROCm version.
- For an artifact, the commit or tag to build.
- Each install step, in order, and each step that checks the install.
- How long the experiments run.

Ask the user for anything you need that they and the artifact leave out. If two sources disagree, ask the user which to follow.

## 4. Propose the hardware

Choose the site, node type or flavor, node count, and lease start and end with the hardware skill. Choose the image with `images.md`, and check that it exists at the site:

```bash
openstack image show -f value -c name CC-Ubuntu24.04-CUDA
```

Show the user the site, node type or flavor, image, node count, and start and end in UTC. Wait for their yes.

## 5. Create the lease

Ask the user to provide a keypair whose private key they have. Compare the fingerprints of the site's keypairs with the local key's. Leave out the `MD5:` prefix that `ssh-keygen` prints.

```bash
openstack keypair list
ssh-keygen -l -E md5 -f ~/.ssh/id_ed25519.pub
```

If no keypair matches, ask the user which public key to import, then:

```bash
openstack keypair create --public-key ~/.ssh/id_ed25519.pub alice-laptop
```

Get the ID of the `public` network:

```bash
openstack network show public -f value -c id
```

Name the lease after yourself and the experiment, as in `claude-fastattn` or `codex-fastattn`. If a lease with that name exists, add a number, as in `claude-fastattn-2`. Give the instance the same name. Set `min` and `max`, or `amount`, to the number of nodes. Times are UTC, as `YYYY-MM-DD HH:MM`. Leave out `--start-date` to start now.

For bare metal:

```bash
openstack reservation lease create \
  --reservation min=1,max=1,resource_type=physical:host,resource_properties='["=", "$node_type", "gpu_a100_pcie"]' \
  --reservation resource_type=virtual:floatingip,network_id=<public network ID>,amount=1 \
  --end-date "2026-12-10 18:00" \
  claude-fastattn
```

For a VM, find the flavor's ID with `openstack flavor list`, then:

```bash
openstack reservation lease create \
  --reservation resource_type=flavor:instance,flavor_id=<flavor ID>,amount=1 \
  --reservation resource_type=virtual:floatingip,network_id=<public network ID>,amount=1 \
  --end-date "2026-12-10 18:00" \
  claude-fastattn
```

At KVM@TACC, leave out the floating IP reservation.

Check the lease every 30 seconds:

```bash
openstack reservation lease show -f json claude-fastattn
```

Wait until `status` is `ACTIVE` and the compute reservation's `status` is `active`. The wait limits are in `instances.md`. On any error, use `failures.md`.

## 6. Boot

Take the compute reservation's `id` from the lease's `reservations`. It is not the lease ID.

For bare metal:

```bash
openstack server create \
  --image CC-Ubuntu24.04-CUDA --flavor baremetal --key-name alice-laptop \
  --network sharednet1 --hint reservation=<reservation ID> \
  claude-fastattn
```

For a VM, make a security group for SSH if `openstack security group show ssh` fails, then boot with the reserved flavor:

```bash
openstack security group create ssh
openstack security group rule create --protocol tcp --dst-port 22 ssh
openstack server create \
  --image CC-Ubuntu24.04 --flavor reservation:<reservation ID> --key-name alice-laptop \
  --network sharednet1 --security-group ssh \
  claude-fastattn
```

Check the instance every 30 seconds until its status is `ACTIVE`:

```bash
openstack server show -f value -c status claude-fastattn
```

If it goes to `ERROR`, read the fault and use `failures.md`:

```bash
openstack server show -f value -c fault claude-fastattn
```

## 7. Attach a floating IP

Find the address the lease reserved, using the floating IP reservation's `id`, and attach it:

```bash
openstack floating ip list --tags reservation:<floating IP reservation ID> -f value -c "Floating IP Address"
openstack server add floating ip claude-fastattn <address>
```

If the lease has no floating IP, allocate one and attach it. Note the address, and delete it at teardown:

```bash
openstack floating ip create public -f value -c floating_ip_address
```

Chameleon reuses addresses. Ignore any old host key for the address:

```bash
ssh-keygen -R <address>
```

## 8. Install

Run every ssh command with `-o BatchMode=yes -o StrictHostKeyChecking=accept-new`. Write the options out in each command, not in a shell variable.

Connect for up to 10 minutes:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> true
```

Run each install step in a login shell:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> 'bash -lc "cd ~/fastattn && ./install.sh"'
```

- For an artifact, clone it into `cc`'s home directory, and check out the commit or tag from step 3.
- Follow `software.md`. If the authors' steps differ from it, follow the authors' steps.
- Set environment variables in `~/.profile` on Ubuntu and `~/.bash_profile` on CentOS Stream.
- Run a step that takes more than a few minutes under `nohup`, with its output in a log file. Read the log until the step ends.
- Note each step and whether it worked. If one fails, use `failures.md`.

If the experiment runs OpenStack commands on the host, ask the user to approve the login that this prints:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> ccauth openrc --output ~/openrc
```

## 9. Check

Check the host with the experiment-validator skill, if it is installed. Give it the requirements and install steps from step 3, and `cc@<address>`.

## 10. Hand over

Give the user whatever they asked for, but also the following:

- `ssh cc@<address>`
- The site, lease name and lease end in UTC.
- Each install step that failed, and each failed check.

To extend the lease, follow `leases.md`:

```bash
openstack reservation lease set --prolong-for 1d claude-fastattn
```

## 11. Tear down

Offer teardown after every build, whether it worked or not. On a yes, delete the instance, any floating IP you allocated in step 7, and the lease:

```bash
openstack server delete --wait claude-fastattn
openstack floating ip delete <address>
openstack reservation lease delete claude-fastattn
```

Then check that nothing from this build is left:

```bash
openstack reservation lease list
openstack server list --name '^claude-'
openstack floating ip list
```

Do not delete any resources that were not created for this build.

## 12. Find an earlier build

If the user asks about a build from an earlier session, run the lists in step 11. Then show its lease and address:

```bash
openstack reservation lease show -f json claude-fastattn
openstack server show -f value -c addresses claude-fastattn
```
