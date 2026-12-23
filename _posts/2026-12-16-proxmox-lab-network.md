---
layout: post
title: "Proxmox Lab Part 1: Firewall and VLANs"
categories: [homelab]
project: proxmox-ha-cluster
tools: [OPNsense, Netgear GS108E, VLANs, Linux networking]
summary: "Before installing Proxmox, I put the lab behind its own OPNsense firewall, split it into VLANs, and tested from the infra network that the lab can't start connections into my home network."
published: true
---

## Goal
Put the whole Proxmox lab behind its own firewall, split into VLANs, reachable from my laptop, and **unable to start any connection to my home network**. This is step 1 of the lab: the network the three Proxmox nodes will sit on.

## Design

### Hardware
- **fw1:** a Beelink GK55 running OPNsense. re0 is LAN, re1 is WAN.
- **sw1:** a Netgear GS108E managed switch.
- No monitor for the Beelink, so everything was done from my Ubuntu laptop over a cable.

### Layout
[![Lab network: home network and ISP router on top, fw1 below it, sw1 trunked from fw1, and the four lab networks INFRA, SERVERS, CLIENTS and SECLAB](/assets/img/proxmox-network/lab-network.svg)](/assets/img/proxmox-network/lab-network.svg)

sw1 must never be cabled to the home router and fw1 at the same time, or it would bridge home and lab and bypass the firewall.

### Networks

| Network | VLAN | Subnet | DHCP | Allowed |
| --- | --- | --- | --- | --- |
| INFRA | untagged | 10.0.50.0/24 | .90-.99 | Anything except home |
| SERVERS | 60 | 10.0.60.0/24 | none | DNS on fw1, internet |
| CLIENTS | 70 | 10.0.70.0/24 | .100-.149 | DNS on fw1, SERVERS, internet |
| SECLAB | 80 | 10.0.80.0/24 | none | Can't start any connection through fw1 |
| PARKING | 999 | none | none | Unused switch ports |

Each network's gateway is fw1 at `.1`. SECLAB can't start any connection through fw1, not even DNS or internet. Attacker and target VMs on VLAN 80 can still talk to each other directly through the switch.

## Build

### fw1 (OPNsense)
- DHCP on INFRA: 10.0.50.90-99, a small pool for my laptop. Everything else on infra gets a static address.
- WAN (re1) gets 10.0.0.60 from the ISP router by DHCP. I unticked **Block private networks**, because this WAN sits on my private home network.
- Created VLANs 60, 70 and 80 on re0, each with its `.1` gateway address, and a DHCP pool on CLIENTS.

![DHCP ranges](/assets/img/proxmox-network/dhcp-ranges.png)

#### Aliases
Two aliases keep the rules readable:
- `HOME_NET` = 10.0.0.0/24
- `LAB_NETS` = 10.0.50.0/24, 10.0.60.0/24, 10.0.70.0/24, 10.0.80.0/24

<details markdown="1">
<summary>Show alias screenshots</summary>

![HOME_NET alias](/assets/img/proxmox-network/alias-home-net.png)
![LAB_NETS alias](/assets/img/proxmox-network/alias-lab-nets.png)

</details>

#### Rules
OPNsense checks rules top to bottom and the first match wins, so each "block" sits above the "pass to any" that would otherwise let the traffic out.

| Interface | Rules, top to bottom |
| --- | --- |
| INFRA | Block to HOME_NET (just below the anti-lockout rule), then the default allow |
| SERVERS | Pass DNS to fw1 · block to HOME_NET · block to LAB_NETS · pass to any |
| CLIENTS | Pass DNS to fw1 · block to HOME_NET · pass to SERVERS · block to LAB_NETS · pass to any |
| SECLAB | Block everything (logged) |
| WAN | Pass TCP 443 from my laptop's IP only, so I can manage fw1 over home Wi-Fi |

All the "block to HOME_NET" rules are IPv4. INFRA also had OPNsense's default "allow LAN IPv6 to any" rule, so I disabled it. That way IPv6 can't become a way around the lab-to-home block.

<details markdown="1">
<summary>Show rule screenshots</summary>

![INFRA rules, with the default IPv6 allow rule disabled](/assets/img/proxmox-network/rules-infra.png)
![SERVERS rules](/assets/img/proxmox-network/rules-servers.png)
![CLIENTS rules](/assets/img/proxmox-network/rules-clients.png)
![SECLAB rules](/assets/img/proxmox-network/rules-seclab.png)
![WAN rules](/assets/img/proxmox-network/rules-wan.png)

</details>

#### Hardening
- GUI login needs a TOTP code from my phone as well as the password. I tested it with OPNsense's login tester before switching over, because without a monitor a lockout would have been hard to recover from.
- WAN IPv6 is set to None. The lab doesn't use IPv6, so fw1 doesn't need a public IPv6 address.

### sw1 (Netgear GS108E)
- Static management IP **10.0.50.2/24**, gateway 10.0.50.1.
- Changed the admin password from the factory default.
- Cabling: fw1 re0 to port 1, laptop to port 6.

| VLAN | Ports |
| --- | --- |
| 1 (INFRA, untagged) | 1-6 untagged |
| 60 SERVERS | 1-4 tagged |
| 70 CLIENTS | 1-4 tagged |
| 80 SECLAB | 1-4 tagged |
| 999 PARKING | 7-8 untagged |

PVIDs: ports 1-6 = 1, ports 7-8 = 999.

## Verification
All tests were run from the laptop on sw1 port 6, with Wi-Fi off and the wired connection on DHCP.

| Test | Expected | Result |
| --- | --- | --- |
| Laptop gets an address by DHCP | 10.0.50.90-99 | Got 10.0.50.98 |
| Ping fw1 10.0.50.1 | Replies | Pass |
| Ping sw1 10.0.50.2 | Replies | Pass |
| Ping 1.1.1.1 | Replies through fw1 | Pass (ttl 56, default route via 10.0.50.1) |
| Ping home router 10.0.0.1 | Fails | Pass (100% packet loss) |
| Ping VLAN gateways 10.0.60.1 / 10.0.70.1 / 10.0.80.1 | Replies | Pass |
| fw1 GUI from home Wi-Fi only (https://10.0.0.60) | Loads | Pass |

The gateway pings confirm the VLAN interfaces are up on fw1. Tagging through sw1 gets tested in Part 3, when a VM on VLAN 60 gets a 10.0.60.x address. The SERVERS, CLIENTS and SECLAB rules get tested then too, once there are VMs on those VLANs.

![Interfaces overview with SERVERS, CLIENTS and SECLAB up](/assets/img/proxmox-network/interfaces-after.png)

## Problems I hit

**1. WAN had no IP at first.** Interfaces > Overview showed no WAN address, and the ISP router didn't list the Beelink. After I checked the cabling and the WAN settings, it picked up 10.0.0.60 by DHCP.

**2. GUI blocked over Wi-Fi.** Firewall > Log Files > Live View showed my laptop's traffic to 10.0.0.60:443 hitting "Default deny" on re1. I had put 443 in the rule's *source* port instead of the *destination* port. Clients use a random source port, so the rule never matched. Fix: source port any, destination port 443.

**3. Lost access to the switch after setting VLANs.** My plan had infra on VLAN 50. Setting ports 1-6 to PVID 50 cut off the switch's management page, and setting PVID 999 on ports 7-8 returned "communication error". It turns out the GS108E only answers management on VLAN 1. I got back in through port 7 (still on VLAN 1), deleted VLAN 50 and used native VLAN 1 as the untagged infra network instead. fw1 sees it as the same untagged LAN (10.0.50.0/24), so addressing and rules didn't change. Management on the default VLAN isn't ideal, but it's what the GS108E allows; a switch with a configurable management VLAN would fix it.

**4. My first round of tests was misleading.** I had Wi-Fi on and the cable on a manual address with no gateway. The internet and home-router pings went out over Wi-Fi instead of through the lab. The giveaway was the home router answering with ttl 64, meaning no router in between. I re-ran everything with Wi-Fi off and the cable on DHCP to test the real lab path.

**5. VLAN interfaces never came up.** Pings to 10.0.60.1, .70.1 and .80.1 failed. Firewall Live View showed them leaving through the WAN (re1), meaning fw1 didn't own those addresses and was sending them to its default route. Interfaces > Overview didn't list SERVERS, CLIENTS or SECLAB, even though they were assigned and configured with static IPs:

![Interfaces overview before the fix: no VLAN interfaces](/assets/img/proxmox-network/interfaces-before.png)

Fix: I applied the VLAN devices under Interfaces > Devices > VLAN. That made the interfaces appear, but still without addresses. Rebooting fw1 made the saved static IPs take effect.

## What I'd change
- **Turn Wi-Fi off and check `ip route` before trusting any test** on a segmented network. A second path out makes a broken setup look like it works (problem 4).
- **Check a switch's management VLAN limits before planning VLANs around it.** The GS108E only answers on VLAN 1, which reshaped my infra network (problem 3).
- **Open Firewall > Live View first.** It pointed straight at the cause of problems 2 and 5.
- **Make sure block rules cover IPv6 too**, not just IPv4.
- **After creating VLANs in OPNsense, confirm they show in Interfaces > Overview with their addresses** before testing anything through them.

## Next
[Part 2](/writeups/proxmox-install-cluster/): installing Proxmox on pve1, pve2 and pve3 at 10.0.50.11, .12 and .13, and joining them into a cluster.
