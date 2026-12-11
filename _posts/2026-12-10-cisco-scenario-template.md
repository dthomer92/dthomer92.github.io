---
layout: post
title: "Cisco Lab: TODO Scenario Name"
categories: [networking]
project: cisco-switching
summary: "A client-style request built and verified on a physical Catalyst 3750G."
tools: [Cisco IOS, Catalyst 3750G]
published: false   # flip to true when the TODOs are filled in
---

## The request
> TODO: paste the "client" requirements exactly as given (e.g. "Accounting and Sales must be on separate VLANs, printers reachable from both...").

## Design
<!-- TODO: topology diagram + a VLAN/IP table. Explain *why* you chose this design. -->

| VLAN | Name | Subnet | Ports |
|------|------|--------|-------|
| 10 | TODO | TODO | TODO |

## Configuration
Key parts only — full sanitized config is linked at the bottom.

```
! TODO: paste relevant snippets
vlan 10
 name TODO
!
interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 10
```

## Verification
```
! TODO: paste output of show vlan brief, show interfaces trunk, ping tests, etc.
```

## Problems I hit
<!-- Recruiters love this section. What broke and how you found it. -->

## Takeaways
- TODO

<!-- Full config: link to the file in your GitHub repo. ALWAYS remove passwords, secrets, SNMP communities and public IPs first. -->
