---
layout: post
title: "Proxmox Lab Part 2: Install, Ansible Baseline and Cluster"
categories: [homelab]
project: proxmox-ha-cluster
tools: [Proxmox VE, Ansible, WireGuard, OPNsense, Linux]
summary: "Installed Proxmox VE on three nodes, gave them the same baseline config with an Ansible role that runs clean a second time, joined them into a quorate cluster, and added a WireGuard VPN so I can manage the lab from home Wi-Fi."
published: true
---

## Goal
Install Proxmox VE on three nodes (pve1, pve2, pve3) on the infra network from [Part 1](/writeups/proxmox-lab-network/), give all three the **same baseline configuration from code** instead of clicking through each one, and join them into **one cluster that keeps quorum with a node down**.

## Design

| Node | IP | sw1 port | Drives |
| --- | --- | --- | --- |
| pve1 | 10.0.50.11/24 | 6 | 2x 512 GB NVMe |
| pve2 | 10.0.50.12/24 | 7 | 2x 512 GB NVMe |
| pve3 | 10.0.50.13/24 | 8 | 2x 512 GB NVMe |

- Gateway and DNS for all three: fw1 at 10.0.50.1.
- Proxmox goes on **one** drive (ext4). The second drive stays empty for ZFS VM storage in Part 3.
- The node ports carry INFRA untagged plus VLANs 60/70/80 tagged, so VMs can be put on any lab VLAN. I moved the nodes to ports 6-8 and the laptop to port 2; ports 3-5 are parked on VLAN 999.
- Baseline config is an Ansible role run from my laptop, one node at a time.
- Cluster: 3 votes, quorum 2, so any one node can go down.

## Build

### Installer USB
- Checked the Proxmox VE 9.3-1 ISO's SHA256 against the download page, wrote it to a USB stick with `dd`, and compared the stick to the ISO with `cmp` before using it.

### Install, one node at a time

![Proxmox installer summary for pve1](/assets/img/proxmox-install/installer-summary-pve1.jpg)

After each install, from the laptop:
```
ssh-copy-id root@10.0.50.12
ssh -o PasswordAuthentication=no root@10.0.50.12 hostname -f
```
I compared the host key fingerprint with the one shown on the node's console before accepting it.

### Ansible baseline
One role, `pve_base`, applied with `serial: 1` so a mistake only ever hits one node. It:
- disables the enterprise and Ceph enterprise repos and adds the no-subscription repo, then runs a full upgrade
- sets the timezone, NTP (chrony) and DNS (search domain + fw1 as nameserver)
- installs admin tools (vim, htop, curl, iperf3)
- makes the `vmbr0` bridge VLAN-aware so VMs can be tagged onto VLANs 60/70/80
- sets a login banner and **key-only SSH** (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`)
- reports when a newer kernel is installed and a reboot is needed

| Step | Command | Result |
| --- | --- | --- |
| Reach all nodes | `ansible pve -m ping` | pong from all 3 |
| Preview | `ansible-playbook site.yml --check --diff` | failed=0, changed=8 per node (after fixing problem 4) |
| Apply | `ansible-playbook site.yml --diff` | failed=0, changed=11 per node, "REBOOT NEEDED" for the new kernel |
| Reboot | one node at a time | new kernel running, `vlan_filtering 1` on vmbr0 |
| Run again | `ansible-playbook site.yml` | **changed=0** on all 3 |

The second run changing nothing shows the role is idempotent: it only changes what isn't already right.

![Second Ansible run: changed=0 on all three nodes](/assets/img/proxmox-install/ansible-second-run.png)

### Cluster
I created the cluster by hand to learn the steps:
```
# on pve1
pvecm create lab-cluster
# on pve2, then pve3
pvecm add 10.0.50.11
```

### Remote access: WireGuard on fw1
Until now I could only manage the lab with the laptop cabled into sw1. I added a WireGuard VPN on fw1 so I can reach the infra network from home Wi-Fi.

| Setting | Value |
| --- | --- |
| Tunnel network | 10.0.90.0/24 (fw1 .1, laptop .2) |
| fw1 listens on | UDP 51820 on WAN, allowed only from my laptop |
| Split tunnel | only 10.0.50.0/24 goes through the tunnel |
| VPN firewall rule | VPN net to INFRA net only |

On the laptop it's a NetworkManager connection that I bring up only when I need it.

## Verification

| Test | Expected | Result |
| --- | --- | --- |
| `pvecm status` | 3 nodes, quorate | Pass: votes 3, quorum 2, Quorate Yes |
| Web UI | pve1-3 all green under one Datacenter | Pass |
| `apt update` on each node | No enterprise repo / 401 errors | Pass on all 3 |
| `ip -d link show vmbr0` | `vlan_filtering 1` | Pass on all 3 |
| SSH with key | Logs in | Pass on all 3, also after the cluster joins |
| SSH with password only | `Permission denied (publickey)` | Pass on all 3 |
| Time and DNS | Synced, lab DNS | Pass: all 3 on the same NTP server within 0.5 ms, nameserver 10.0.50.1 |
| VPN from home Wi-Fi | Reach nodes and web UI | Pass: pings to pve1-3 and sw1, web UI loads |

![Datacenter view with pve1, pve2 and pve3 all green](/assets/img/proxmox-install/cluster-datacenter-view.png)

## Problems I hit

**1. pve1 was installed with the wrong DNS server.** The installer summary above shows DNS 10.0.50.11, pve1 itself, instead of fw1 at 10.0.50.1. The Ansible role sets the nameserver, so the first real run fixed it. This is a good argument for config from code: the same file fixes a typo on every node.

**2. Old Proxmox installs on the second drives.** pve2's second drive still held an old Proxmox install with four VMs. The installer renamed its volume group to `pve-OLD-…` so it wouldn't clash with the new one. I deactivated and removed the old volume group and wiped the drive. pve1's second drive also had old data, which I wiped.

**3. Drive names changed between the installer and the installed system.** On pve2 the installer called the install drive `nvme0n1`, but the installed system boots from `nvme1n1`; pve1 and pve3 swapped too. NVMe numbering isn't guaranteed to stay the same, so anything that touches drives later uses `/dev/disk/by-id` and checks what's mounted instead of trusting `nvme0n1`.

**4. Ansible's preview failed on a fresh node.** `--check` failed with "No package matching 'vim' is available". A fresh install has no package lists, and check mode doesn't really run `apt update`. I changed the role to skip the package install in check mode when there are no package lists yet, with a message saying why; the real run is unchanged.

**5. pve3's cluster join failed twice** with "401 authentication failure" (visible in the task log above) before succeeding on the third try.

**6. pve3's second drive disappeared.** The installer saw two NVMe drives, but the installed system only sees one. Not fixed yet; pve3 gets its ZFS storage once it's sorted.

**7. WireGuard handshakes were blocked.** Firewall > Live View showed the laptop's handshakes to UDP 51820 hitting "Default deny" on WAN. I had created the pass rule on the VPN tab instead of the WAN tab. Moving it to WAN fixed that.

**8. WireGuard still didn't answer.** The status page showed the laptop peer down with nothing sent or received:

![WireGuard status: laptop peer down, 0 sent and received](/assets/img/proxmox-install/wireguard-status-peer-down.png)

The **Enable WireGuard** checkbox, at the bottom of the Peers tab, wasn't ticked. Ticking it brought the tunnel up.

![Enable WireGuard checkbox at the bottom of the Peers tab](/assets/img/proxmox-install/wireguard-peers-enable.png)

## What I'd change
- **Read the installer summary line by line before clicking Install.** A one-digit DNS typo made it through (problem 1).
- **Never trust `nvme0n1`.** Use `/dev/disk/by-id` and check what's mounted before touching a disk (problem 3).
- **Wipe old drives before installing**, so the installer doesn't have to rename leftover volume groups (problem 2).
- **Run every playbook twice.** `changed=0` on the second run is the quickest proof the automation is right.
- **Firewall Live View first, again.** It found the WireGuard rule on the wrong tab in seconds (problem 7).

## Next
Part 3: ZFS storage on each node's second drive, a test VM on VLAN 60, replication between nodes, and HA failover.
