---
name: environment
description: Build an experiment environment on Chameleon Cloud from the user's description or an artifact repository. Reserve hardware, boot an image, and install the software. Use when the user asks to set up an environment, reproduce an experiment, or evaluate an artifact on Chameleon.
---

# Build an experiment environment on Chameleon

Facts about Chameleon are in `../references/`. Read the file a step names before you run it.

Every lease spends the user's allocation. Get the user's yes on the hardware, image and lease times before you create a lease.

Follow the user's instructions and, for an artifact, the authors' steps. Ask the user before you depart from either.

Name the build after yourself and the experiment, as in `claude-fastattn` or `codex-fastattn`.

Log every command you run for the build to `<build name>.log` in the folder the user works in. That includes the commands of the hardware and experiment-validator skills. Write the UTC time and the command first, then run it with its output appended:

```bash
date -u +%FT%TZ >> claude-fastattn.log
cat >> claude-fastattn.log <<'EOF'
openstack server show -f value -c status claude-fastattn
EOF
openstack server show -f value -c status claude-fastattn 2>&1 | tee -a claude-fastattn.log
```

## 1. Install the clients

Install the OpenStack client, Chameleon's Blazar client and ccauth into one Python environment:

```bash
uv venv --allow-existing ~/.venvs/chameleon
uv pip install --python ~/.venvs/chameleon python-openstackclient chameleon-blazarclient chameleon-ccauth
```

Start every shell with this line, using the ID of the site you build at (`sites.md`) -- tacc is just an example. Take `<version>` from `version` in `../../.claude-plugin/plugin.json`. If that file is missing, leave out `/<version>`. Put your own name in the brackets, as in the build name:

```bash
export PATH="$HOME/.venvs/chameleon/bin:$PATH" OS_CLOUD=tacc CHAMELEON_USER_AGENT="testbed-skills-chameleon/<version> (claude)"
```

Pass `-A "$CHAMELEON_USER_AGENT"` to every `curl` to Chameleon. The `openstack` and `ccauth` clients have no User-Agent setting. Run them as they are.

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

Check that the image's OS still gets security updates, using its product and release from `instances.md`:

```bash
curl -s https://endoflife.date/api/v1/products/ubuntu | jq -r '.result.releases[] | select(.name == "20.04") | .isEol'
curl -s https://endoflife.date/api/v1/products/centos-stream | jq -r '.result.releases[] | select(.name == "9") | .isEol'
```

If it prints `true`, plan a bastion (`instances.md`).

If you can't tell the image's OS and release, or endoflife.date doesn't list them, tell the user the OS may get no security updates. Ask whether to use a bastion before you continue.

Show the user the site, node type or flavor, image, node count, and start and end in UTC. For a bastion, also show its flavor or node type. Say that the OS gets no security updates, and name the requirement that needs that OS. Offer a supported OS with no bastion instead. Wait for their yes.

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

Name the lease after the build. If a lease with that name exists, add a number, as in `claude-fastattn-2`. Give the instance the same name. Set `min` and `max`, or `amount`, to the number of nodes. Times are UTC, as `YYYY-MM-DD HH:MM`. Leave out `--start-date` to start now.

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

For a bastion, make a second lease for it, as in `claude-fastattn-bastion`. Move the floating IP reservation to that lease. Name the bastion instance after its lease.

Wait for the lease in one command. It checks every 30 seconds for up to 9 minutes, then prints the status:

```bash
for i in $(seq 18); do
  status=$(openstack reservation lease show -f value -c status claude-fastattn)
  case $status in ACTIVE|ERROR) break ;; esac
  sleep 30
done
echo "$status"
```

Give each wait a 10-minute timeout in your shell tool. Run it again until it prints `ACTIVE` or `ERROR`, up to the wait limits in `instances.md`.

When it prints `ACTIVE`, check that the compute reservation's `status` is `active`:

```bash
openstack reservation lease show -f json claude-fastattn
```

On any error, use `failures.md`.

## 6. Boot

Boot the bastion the same way as the host, from `CC-Ubuntu24.04`.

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

Wait for the instance the same way, until it prints `ACTIVE` or `ERROR`:

```bash
for i in $(seq 18); do
  status=$(openstack server show -f value -c status claude-fastattn)
  case $status in ACTIVE|ERROR) break ;; esac
  sleep 30
done
echo "$status"
```

If it goes to `ERROR`, read the fault and use `failures.md`:

```bash
openstack server show -f value -c fault claude-fastattn
```

## 7. Record the hardware

Save the catalog record of the hardware the build got to `<build name>-hardware.json` in the folder the user works in.

For bare metal, find each host in the compute reservation, then its node ID:

```bash
openstack reservation allocation list host --reservation-id <reservation ID> -f json \
  | jq -r '.[] | select(.reservations | length > 0) | .resource_id'
openstack reservation host show -f value -c hypervisor_hostname <host ID>
```

Save the record of each node, using the site ID:

```bash
for uid in <node IDs>; do curl -s -A "$CHAMELEON_USER_AGENT" https://api.chameleoncloud.org/sites/uc/clusters/chameleon/nodes/$uid; done \
  | jq -s . > claude-fastattn-hardware.json
```

For a VM, save the flavor's record:

```bash
curl -s -A "$CHAMELEON_USER_AGENT" https://api.chameleoncloud.org/sites/kvm/flavors \
  | jq '[.items[] | select(.name == "g1.h100.pci.1")]' > claude-fastattn-hardware.json
```

## 8. Attach a floating IP

Find the address the lease reserved, using the floating IP reservation's `id`, and attach it:

```bash
openstack floating ip list --tags reservation:<floating IP reservation ID> -f value -c "Floating IP Address"
openstack server add floating ip claude-fastattn <address>
```

If the lease has no floating IP, allocate one and attach it. Note the address, and delete it at teardown:

```bash
openstack floating ip create public -f value -c floating_ip_address
```

For a bastion, attach the floating IP to the bastion. Get the fixed IPs of both instances:

```bash
openstack server show -f value -c addresses claude-fastattn
```

Chameleon reuses addresses. Ignore any old host key for each address you connect to:

```bash
ssh-keygen -R <address>
```

## 9. Install

Run every ssh command with `-o BatchMode=yes -o StrictHostKeyChecking=accept-new`. Write the options out in each command, not in a shell variable.

Connect for up to 10 minutes, in one command:

```bash
for i in $(seq 18); do
  ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new -o ConnectTimeout=10 cc@<address> true && { echo connected; break; }
  sleep 20
done
```

If it doesn't print `connected`, use `failures.md`.

For a bastion, connect to the bastion first. Then add `-J cc@<bastion address>` to every ssh and scp command for the host, and use the host's fixed IP. Accept SSH on the host only from the bastion's fixed IP. For bare metal, add a rule for the bastion:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new -J cc@<bastion address> cc@<host fixed IP> 'sudo firewall-cmd --permanent --add-rich-rule="rule family=ipv4 source address=<bastion fixed IP> service name=ssh accept" && sudo firewall-cmd --reload'
```

Remove the general SSH rule until the next reboot, then connect again through the bastion:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new -J cc@<bastion address> cc@<host fixed IP> 'sudo firewall-cmd --remove-service=ssh'
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new -J cc@<bastion address> cc@<host fixed IP> true
```

If that works, remove the general SSH rule for good:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new -J cc@<bastion address> cc@<host fixed IP> 'sudo firewall-cmd --permanent --remove-service=ssh'
```

If it fails, reboot the host with `openstack server reboot claude-fastattn`. That restores the general rule. Check the bastion's fixed IP, then try again.

For a VM:

```bash
openstack security group create ssh-from-bastion
openstack security group rule create --protocol tcp --dst-port 22 --remote-ip <bastion fixed IP>/32 ssh-from-bastion
openstack server add security group claude-fastattn ssh-from-bastion
openstack server remove security group claude-fastattn ssh
```

Run each install step in a login shell. Log all of its output, and read only the last 50 lines and the exit code:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> 'bash -lc "cd ~/fastattn && ./install.sh; echo exit \$?"' 2>&1 \
  | tee -a claude-fastattn.log | tail -n 50
```

- For an artifact, clone it into `cc`'s home directory, and check out the commit or tag from step 3.
- Follow `software.md`. If the authors' steps differ from it, follow the authors' steps.
- Set environment variables in `~/.profile` on Ubuntu and `~/.bash_profile` on CentOS Stream.
- Note each step and whether it worked. If one fails, use `failures.md`.

Run a step that takes more than a few minutes under `nohup`. Name its log and exit code files after the step:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> 'rm -f ~/install.exit; nohup bash -lc "cd ~/fastattn && ./install.sh; echo \$? > ~/install.exit" > ~/install.log 2>&1 < /dev/null &'
```

Wait for it in one command, as for the lease. It prints the last 50 lines of the log, then the exit code or `running`:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> 'for i in $(seq 54); do [ -f ~/install.exit ] && break; sleep 10; done; tail -n 50 ~/install.log; cat ~/install.exit 2>/dev/null || echo running'
```

If the experiment runs OpenStack commands on the host, ask the user to approve the login that this prints:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new cc@<address> ccauth openrc --output ~/openrc
```

## 10. Check

If the experiment-validator skill is installed and the user hasn't asked for a check, ask whether to check the host with it. Skip to step 11 on a no. On a yes, give it the requirements and install steps from step 3, and `cc@<address>`. For a bastion, give it the host's fixed IP and `cc@<bastion address>`.

## 11. Hand over

Give the user whatever they asked for, but also the following:

- `ssh cc@<address>`, or `ssh -J cc@<bastion address> cc@<host fixed IP>` for a bastion
- The site, lease name and lease end in UTC.
- Each install step that failed, and each failed check.
- The paths of the command log and the hardware record.

To extend the lease, follow `leases.md`:

```bash
openstack reservation lease set --prolong-for 1d claude-fastattn
```

## 12. Tear down

Offer teardown after every build, whether it worked or not. On a yes, delete the instance, any floating IP you allocated in step 8, and the lease. Delete the bastion and its lease the same way:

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

## 13. Find an earlier build

If the user asks about a build from an earlier session, run the lists in step 12. Then show its lease and address:

```bash
openstack reservation lease show -f json claude-fastattn
openstack server show -f value -c addresses claude-fastattn
```
