# Architecture

## Topology summary
- VirtualBox NAT Network provides WAN access to pfSense
- VirtualBox Host-Only network is the internal LAN (LAB-LAN)
- pfSense provides routing, firewalling, and DHCP
- Windows Server provides AD DS and DNS (lab.local)
- Windows 10 client is domain-joined and enrolled into Intune (MDM)

## Key references
- Architecture doc: docs/00-overview/architecture.md
- IP plan: docs/00-overview/ip-plan.md
- Diagram: docs/00-overview/network-diagram.md
