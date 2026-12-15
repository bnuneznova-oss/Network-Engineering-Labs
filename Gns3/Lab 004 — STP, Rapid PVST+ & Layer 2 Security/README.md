# Lab 004 — Rapid PVST+ & Layer 2 Security

**Author:** Bienvenido Martínez — Cisco CCNA  
**Work order:** NET-004  
**Environment:** GNS3 / Cisco IOS  
**Status:** Implemented — final validation in progress

## Overview

This lab implements a redundant Layer 2 network using three interconnected switches. It focuses on loop prevention, predictable Root Bridge election, VLAN segmentation, access-port protection, and incident diagnosis and recovery.

## Objectives

- Implement Rapid PVST+ across a triangular switching topology.
- Establish primary and secondary Root Bridge priorities for the production and management VLANs.
- Configure 802.1Q trunks and dedicated native and management VLANs.
- Protect host-facing interfaces with PortFast, BPDU Guard and Port Security using sticky MAC learning.
- Harden unused switch ports using a dedicated parking-lot VLAN and administrative shutdown.
- Validate redundancy and simulate unauthorized device connections.

## Topology

```text
                 SW1
          Root Bridge (primary)
             /        \
            /          \
          SW2 -------- SW3
      (secondary)
       /   \          /   \
     PC1   PC2      PC3   PC4
```

| Link | Endpoint A | Endpoint B |
|---|---|---|
| Trunk | SW1 Et0/0 | SW2 Et0/2 |
| Trunk | SW1 Et0/1 | SW3 Et0/2 |
| Trunk | SW2 Et0/3 | SW3 Et0/3 |
| Access | SW2 Et0/0 | PC1 |
| Access | SW2 Et0/1 | PC2 |
| Access | SW3 Et0/0 | PC3 |
| Access | SW3 Et0/1 | PC4 |

An additional switch (IOU1) was used temporarily to simulate an unauthorized switch connection during the BPDU Guard test.

## VLAN allocation

| VLAN | Name | IPv4 subnet | Purpose |
|---|---|---|---|
| 10 | SALES | 192.168.10.0/24 | User network |
| 20 | IT | 192.168.20.0/24 | User network |
| 99 | MANAGEMENT | Management subnet | Switch management |
| 998 | PARKING-LOT | — | Unused interfaces |
| 999 | NATIVE | — | Native VLAN on trunks |

## Host addressing

| Device | VLAN | IPv4 address |
|---|---|---|
| PC1 | 10 | 192.168.10.10/24 |
| PC2 | 20 | 192.168.20.10/24 |
| PC3 | 10 | 192.168.10.20/24 |
| PC4 | 20 | 192.168.20.20/24 |

Management SVIs on SW1, SW2 and SW3 use host addresses ending in .100, .101 and .102 respectively in VLAN 99. No router or default gateway is required for this isolated Layer 2 lab. Inter-VLAN routing is intentionally outside its scope.

## Implementation

### Rapid PVST+ and Root Bridge election

All three switches were configured to use Rapid PVST+. The following base priorities apply to VLANs 10, 20 and 99:

| Switch | Base priority | Intended role |
|---|---:|---|
| SW1 | 24576 | Primary Root Bridge |
| SW2 | 28672 | Secondary Root Bridge |
| SW3 | 32768 | Default priority |

The displayed Bridge ID priority includes the VLAN ID (extended system ID). VLAN 999 was not assigned a custom Root Bridge priority as part of this work order.

### Trunking and access ports

- 802.1Q trunks use VLAN 999 as the native VLAN.
- Allowed VLANs: 10, 20, 99 and 999.
- Host-facing access ports are assigned to their respective user VLANs.
- PortFast and BPDU Guard protect the four host-facing interfaces.
- Port Security with sticky MAC learning is configured on all four host-facing ports, using the default maximum of one secure MAC and the default shutdown violation mode.

### Unused port security

| Switch | Protected interfaces | Count |
|---|---|---:|
| SW1 | Et14/0–3 | 4 |
| SW2 | Et14/0–3, Et15/0–3 | 8 |
| SW3 | Et14/0–3, Et15/0–3 | 8 |
| **Total** | | **20** |

These interfaces were assigned to VLAN 998 in access mode and administratively shut down. The virtual lab uses a reduced hardening scope of at least four unused interfaces per switch. In a production deployment, all unused interfaces should be secured according to the applicable policy.

## Troubleshooting case — BPDU Guard violation

An unauthorized switch was temporarily connected to SW2 Et0/0 in place of the authorized PC. BPDU Guard detected the received BPDU and placed the interface into the err-disabled state.

The incident was diagnosed using `show interfaces status err-disabled`, which reported `bpduguard` as the reason. The unauthorized switch was removed, the original PC was reconnected, and the interface was manually recovered using `shutdown` followed by `no shutdown`.

The err-disabled condition and its cause were captured as evidence. The recovery procedure was performed and reported by the lab author.

## Verification and acceptance tests

| Test | Status |
|---|---|
| Rapid PVST+ configured across all switches | Confirmed |
| Root Bridge priority and port roles for VLAN 10 | Confirmed |
| Root Bridge priority verification for VLANs 20 and 99 | Performed; complete evidence not yet consolidated |
| Alternate port blocking in normal topology | Confirmed |
| Alternative path toward SW1 through SW3 | Observed; triggering event not independently established by the screenshot |
| BPDU Guard violation and diagnosis | Confirmed |
| Manual recovery after BPDU Guard violation | Performed |
| Port Security and sticky MAC configuration | Confirmed |
| Sticky MAC operational verification on SW3 | Pending final evidence |
| Unauthorized MAC violation and recovery | Pending validation |
| Unused port hardening within agreed lab scope | Confirmed |
| Link failure and recovery | Pending complete before/after evidence |
| Primary Root Bridge failure and secondary election | Pending validation evidence |
| Final trunk operational state and connectivity | Pending final evidence |
| Final configuration persistence after corrections | Pending complete confirmation |

### Observed Spanning Tree behavior

For VLAN 10, SW3 displayed Et0/2 as Root Forwarding, Et0/3 as Alternate Blocking and Et0/0 as Designated Forwarding (Edge). SW1's displayed Root Bridge priority was 24586. A later VLAN 99 capture on SW2 showed an alternative path through Et0/3 with a total Root Path Cost of 200.

## Post-implementation review

The initial review identified inconsistent Spanning Tree modes on SW2 and SW3, missing Port Security and sticky MAC configuration on SW3, and incomplete unused-port hardening. These configuration findings were addressed. Remaining work is focused on operational validation and final evidence rather than known configuration omissions within the agreed scope.

## Lessons learned

- Consistent Spanning Tree modes across interconnected switches are important.
- A redundant physical topology must be supported by correct logical port roles and failure testing.
- BPDU Guard and Port Security protect against different conditions and require separate validation.
- Interface ranges simplify repetitive configuration and reduce manual effort.
- Configuration review, operational verification and incident recovery are distinct parts of a network change.

## Documentation and methodology

Supporting device configurations and screenshots are maintained in the lab directory as available. The implementation was performed using CCNA knowledge, Cisco IOS integrated help and command completion, without external technical assistance during configuration. A separate post-implementation review was used to identify and correct omissions.

DHCP Snooping, Dynamic ARP Inspection and inter-VLAN routing are outside the scope of this lab.

---

Part of the [Network Engineering Labs](https://github.com/bnuneznova-oss/Network-Engineering-Labs) portfolio.
