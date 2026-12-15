# Network Engineering Labs

Hands-on networking labs using GNS3, focused on network configuration, troubleshooting, routing, switching, security, and continuous professional development.

**Author:** Bienvenido Martínez | Cisco Certified Network Associate (CCNA)

## About this repository

This portfolio documents practical networking exercises designed to simulate real-world infrastructure requirements and technical support scenarios. Its purpose is to strengthen the skills required for network engineering, infrastructure administration, and network security roles.

## Lab index

| Lab | Title | Technologies and skills |
|---|---|---|
| 001 | OSPF & DHCP | Dynamic routing, IPv4 addressing, DHCP, connectivity verification |
| 002 | VLANs, EtherChannel & Inter-VLAN Routing | VLAN segmentation, 802.1Q trunking, LACP, router-on-a-stick, OSPF |
| 003 | Static Routing, NAT/PAT, ACLs & SSH | Static and default routes, NAT overload, extended IPv4 ACLs, secure remote management |
| 004 | Rapid PVST+ & Layer 2 Security | Redundant switching, root bridge priorities, PortFast, BPDU Guard, Port Security, sticky MAC learning, unused-port hardening |

Explore the [GNS3 lab directory](./Gns3) for individual lab documentation, configurations, topology diagrams, and available validation screenshots.

## Learning methodology

- Work from defined technical requirements and simulated enterprise scenarios.
- Perform initial configuration and troubleshooting independently, using Cisco IOS built-in help and diagnostic tools rather than external technical assistance.
- Verify network behavior and investigate configuration errors.
- Review findings, implement corrections, and document lessons learned.
- Distinguish completed implementations from tests that still require validation or supporting evidence.

## Technical competencies

- **Routing:** IPv4 addressing, static routing, default routes, OSPF and NAT/PAT.
- **Switching:** VLANs, 802.1Q trunks, EtherChannel (LACP), inter-VLAN routing and Rapid PVST+.
- **Network security:** Extended ACLs, SSH, BPDU Guard, Port Security, sticky MAC addresses and parking-lot VLANs.
- **Network services:** DHCP and management connectivity.
- **Troubleshooting:** Connectivity testing, routing and switching diagnostics, security violation identification and interface recovery.

## Tools and environment

- GNS3
- Cisco IOS virtual routers and switches
- Virtual PCs (VPCS)
- GitHub for technical documentation and version control

## Featured troubleshooting scenario

In Lab 004, an additional switch was temporarily connected to a BPDU Guard-protected access port. The port entered the `err-disabled` state. The violation was diagnosed, the unauthorized switch was removed, and the interface was manually recovered. The lab also includes a redundant Layer 2 topology and verification of Spanning Tree port roles and alternate paths.

## Documentation and progress

This repository is an ongoing learning portfolio. Individual lab READMEs describe the scope, implementation, available evidence, and any outstanding validation. Lab 004 uses a representative sample of unused interfaces for port hardening; production deployments should secure all unused ports.

## Professional development

My goal is to apply my CCNA knowledge and previous technical support experience to practical network engineering, infrastructure administration, and cybersecurity challenges. New labs will be added as I continue developing and validating these skills.

---

**Repository:** [Network-Engineering-Labs](https://github.com/bnuneznova-oss/Network-Engineering-Labs)
