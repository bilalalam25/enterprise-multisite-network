# Enterprise Multisite Network

A scalable, secure and redundant enterprise network designed, implemented and tested using Cisco Packet Tracer.

## Network Topology

![Enterprise Network Topology](topology/network-topology.png)

## Project Overview

This project simulates the enterprise network infrastructure of ABC Technologies Pvt. Ltd., a fictional organization operating across Delhi and Bengaluru.

The network is designed to accommodate 120 users, using a three-tier headquarters architecture and a collapsed-core branch architecture.

| Parameter | Details |
|---|---|
| Headquarters | Delhi — 80 planned users |
| Branch Office | Bengaluru — 40 planned users |
| Infrastructure Devices | 14 |
| Routers | 3 |
| Multilayer Switches | 5 |
| Access Switches | 6 |
| Representative Endpoints | 8 PCs and 3 servers |
| Simulation Platform | Cisco Packet Tracer 9.0.1 |

## Business Requirements

- Reliable connectivity between headquarters and branch offices.
- Departmental network segmentation and controlled guest access.
- Redundant network paths and default gateways at headquarters.
- Centralized network services across both locations.
- Secure administrative access and endpoint protection.
- Scalable IP addressing to accommodate future growth.

## Project Scope

The project covers network architecture, VLSM addressing, Layer 2 switching, Layer 3 routing, WAN connectivity, gateway redundancy, centralized network services, network security, troubleshooting and functional testing.

Production deployment, encrypted WAN connectivity, wireless deployment and exhaustive device-level failover testing are outside the project scope.

## Technologies Implemented

| Category | Technologies |
|---|---|
| Network Architecture | Hierarchical design, VLSM, IPv4 addressing |
| Switching | VLANs, 802.1Q trunking, Rapid PVST+, LACP EtherChannel |
| Routing | OSPF, static routing, default routing, inter-VLAN routing |
| High Availability | HSRP, redundant uplinks, OSPF ECMP |
| Network Services | DHCP, DHCP relay, DNS, NTP, NAT/PAT |
| Network Security | Standard and extended ACLs, SSH, port security, DHCP snooping, DAI |
| Access-Layer Hardening | PortFast, BPDU Guard, parking VLAN, unused port shutdown |

## Testing and Validation

| Validation Category | Result |
|---|---|
| Final Integration Testing | 7/7 passed |
| Representative Failover Testing | 4/4 passed |
| Final Configuration Audit | 10/10 passed |

Successfully validated failover scenarios:

- OSPF routed link failure.
- HSRP active gateway SVI failure.
- EtherChannel physical member failure.
- Rapid PVST+ access-switch uplink failure.

## Technical Documentation

| Document | Description |
|---|---|
| [Network Architecture](documentation/04-network-architecture.md) | Hierarchical network design and topology |
| [IP Addressing Plan](documentation/05-ip-addressing-plan.md) | VLSM, VLANs and subnet allocation |
| [Device Baseline Configuration](documentation/06-device-baseline-configuration.md) | Initial device configuration and secure access |
| [Layer 3 Backbone](documentation/07-layer3-backbone-implementation.md) | Routed infrastructure and interface addressing |
| [OSPF Implementation](documentation/08-ospf-implementation.md) | Dynamic routing and path redundancy |
| [VLANs and Trunking](documentation/09-vlan-trunking-implementation.md) | Departmental network segmentation |
| [EtherChannel and RSTP](documentation/10-etherchannel-rstp-implementation.md) | Layer 2 redundancy and link aggregation |
| [Inter-VLAN Routing and HSRP](documentation/11-inter-vlan-hsrp-implementation.md) | Departmental routing and gateway redundancy |
| [WAN Routing](documentation/12-wan-routing-implementation.md) | Inter-site connectivity |
| [Network Services](documentation/13-network-services-implementation.md) | DHCP, DNS, NTP and NAT/PAT |
| [Network Security](documentation/14-network-security-implementation.md) | Access restrictions and layered security |
| [Final Validation Report](documentation/15-final-validation-report.md) | Integration, failover and configuration audit results |

## Verification Evidence

Each implementation stage includes technical verification and supporting screenshots.

| Testing Stage | Evidence |
|---|---|
| Device Baseline | [View Verification](testing/01-baseline/) |
| Layer 3 Backbone | [View Verification](testing/02-layer3-backbone/) |
| OSPF Routing | [View Verification](testing/03-ospf-routing/) |
| VLANs and Trunking | [View Verification](testing/04-vlan-trunking/) |
| EtherChannel and RSTP | [View Verification](testing/05-etherchannel-rstp/) |
| Inter-VLAN Routing and HSRP | [View Verification](testing/06-inter-vlan-hsrp/) |
| WAN Routing | [View Verification](testing/07-wan-routing/) |
| Network Services | [View Verification](testing/08-network-services/) |
| Network Security | [View Verification](testing/09-network-security/) |

## Download the Project

[Download the final Packet Tracer topology](topology/ABC-Enterprise-Network-Final.pkt)

Open the file using Cisco Packet Tracer 9.0.1 or a compatible version.

## Simulation Limitations

This project represents a simulated enterprise network using representative endpoints rather than a live production deployment.

WAN connectivity and external services are simulated.

## Author

**Mohammed Bilal Alam**

Interested in enterprise networking, network infrastructure, troubleshooting and network operations.

[GitHub Profile](https://github.com/bilalalam25)

## License

This project is licensed under the MIT License.
