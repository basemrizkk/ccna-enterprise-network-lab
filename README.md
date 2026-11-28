# Enterprise Network Lab: Multi-Branch CCNA Project

A Cisco Packet Tracer lab that connects three branch offices (Cairo, Mans, Alex) to each other and to the internet. It covers routing, switching, address translation, access control and network services in one topology.

**Goal:** every PC in every branch can reach every other PC and the internet, while access to specific services is controlled by policy.

## Topology

![Network topology](topology/topology.png)

| Segment | Network |
|---|---|
| Cairo LAN (Log, TFTP and NTP servers) | 192.168.4.0/24 |
| Cairo to Mans (serial) | 192.168.3.0/30 |
| Cairo to Alex (serial) | 192.168.5.0/30 |
| Cairo to ISP (serial) | 200.1.1.0/30 |
| Mans, VLAN 10 (Sales) | 192.168.1.0/24 |
| Mans, VLAN 20 (IT) | 192.168.2.0/24 |
| Alex, VLAN 10 (Sales) | 192.168.6.0/24 |
| Alex, VLAN 20 (IT) | 192.168.7.0/24 |

Each branch has one distribution switch (DSW) connected to two access switches through EtherChannel bundles.

## What is implemented

### Routers
- Base configuration: hostname, enable secret, VTY password, login banner, password encryption
- Router-on-a-stick with sub-interfaces for the VLANs
- Serial point-to-point links
- DHCP for the Sales and IT networks on the Mans and Alex routers
- OSPF area 0 across all branches
- Default route from Cairo to the ISP, advertised to the other branches through OSPF
- NAT on the Cairo router for internet access
- Extended ACL: IT is permitted to reach the Facebook server, Sales is denied
- NTP: all routers synchronize time with the NTP server in Cairo
- Syslog: all routers send logs to the central log server
- Configuration saved to NVRAM and backed up to the TFTP server

### Switches
- Base configuration: hostname, enable secret, VTY password, banner, password encryption
- VLAN 10 (Sales) and VLAN 20 (IT); access ports F0/5-10 in VLAN 10 and F0/11-20 in VLAN 20
- 802.1Q trunk links
- EtherChannel using PAgP
- Distribution switch configured as root bridge for VLANs 1, 10 and 20
- PortFast and port security on access ports
- Configuration saved to NVRAM and backed up to TFTP

## Repository structure

```
.
├── README.md
├── topology/        Topology diagram
├── packet-tracer/   Packet Tracer file (.pkt)
├── configs/         Exported device configurations
└── docs/            Original lab objectives
```

## How to run

1. Install Cisco Packet Tracer.
2. Open `packet-tracer/ccna-final-lab.pkt`.
3. Wait for the links to converge, then test connectivity from the PCs to the servers and to the internet hosts.

## Skills demonstrated

VLANs, inter-VLAN routing, STP root placement, EtherChannel (PAgP), OSPF, DHCP, NAT, ACLs, NTP, syslog, TFTP backups, device hardening.
