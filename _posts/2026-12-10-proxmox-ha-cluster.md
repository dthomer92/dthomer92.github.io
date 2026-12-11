---
layout: post
title: "Building a 3-Node Proxmox HA Cluster"
categories: [homelab]
project: proxmox-ha-cluster
summary: "How I built a highly available Proxmox cluster for my home lab, and the IP scheme I use to keep it sane."
tools: [Proxmox VE, Corosync, Linux]
published: false   # flip to true when the TODOs are filled in
---

## Goal
<!-- TODO: one or two sentences. What did you want the lab to do? (e.g. run services that survive a node failure, practice sysadmin + security work) -->

## Hardware
| Node | Model | CPU | RAM | Storage |
|------|-------|-----|-----|---------|
| pve1 | TODO  | TODO | TODO | TODO |
| pve2 | TODO  | TODO | TODO | TODO |
| pve3 | TODO  | TODO | TODO | TODO |

## Network design
I address every VM and container as **10.0.&lt;VLAN&gt;.&lt;VM ID&gt;**, so VM 100 on VLAN 10 is `10.0.10.100`. The IP tells you the VLAN and the Proxmox ID at a glance.

<!-- TODO: add a diagram image: ![Lab diagram](/assets/img/proxmox-lab.png) -->

| VLAN | Purpose | Subnet |
|------|---------|--------|
| 10 | TODO | 10.0.10.0/24 |

## Build steps
1. TODO: install / cluster creation (`pvecm create`, `pvecm add`)
2. TODO: shared or replicated storage choice and why
3. TODO: HA groups and resources

```bash
# Example: verify quorum
pvecm status
```

## Testing failover
<!-- TODO: what you did (pulled power on a node?), what happened, how long migration took. Screenshots help. -->

## What I learned / what I'd change
- TODO
