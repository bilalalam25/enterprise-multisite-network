# Network Architecture Design

## 1. Architecture Overview

ABC Technologies Pvt. Ltd. uses a hierarchical enterprise network architecture.

The design follows the traditional three-tier model:

1. Core Layer
2. Distribution Layer
3. Access Layer

The headquarters will implement a full three-tier architecture, while the Bengaluru branch will use a collapsed core/distribution design to reduce unnecessary infrastructure complexity.

## 2. Headquarters Architecture

### Core Layer
- Two Layer 3 switches.
- Provide the high-speed network backbone.
- Connect distribution switches.
- Maintain redundant paths.
- Connect to the WAN edge router.

### Distribution Layer
- Two Layer 3 switches.
- Perform inter-VLAN routing.
- Apply departmental access control policies.
- Connect access switches.
- Provide redundant upstream connectivity.

### Access Layer
- Four Layer 2 switches.
- Connect employee workstations and printers.
- Assign switch ports to appropriate VLANs.
- Implement port security.
- Provide redundant uplinks where supported.

## 3. Branch Architecture

The Bengaluru branch will use a collapsed core/distribution architecture.

### Collapsed Core/Distribution Layer
- One Layer 3 switch.
- Perform inter-VLAN routing.
- Connect the branch access switches.
- Provide connectivity to the branch WAN router.

### Access Layer
- Two Layer 2 switches.
- Connect employee workstations and printers.
- Provide VLAN-based network segmentation.
- Implement appropriate access-layer security.

## 4. WAN Connectivity

The two offices will communicate through a routed WAN connection.

The design will use:

- One WAN edge router at each site.
- OSPF for dynamic route exchange.
- Separate IP addressing for WAN links.
- Appropriate routing and access control policies.

## 5. Redundancy Strategy

The headquarters design will incorporate:

- Redundant core switches.
- Redundant distribution switches.
- Multiple upstream connectivity paths.
- Spanning Tree Protocol for Layer 2 loop prevention.
- Appropriate first-hop gateway redundancy where supported.

The branch will use a simplified architecture appropriate to its smaller size.

## 6. Network Segmentation

Separate VLANs will be created for:

- HR
- Finance
- IT
- Sales
- Management
- Guest Network
- Network Management

Each VLAN will have an assigned IP subnet.

## 7. Routing Strategy

- Inter-VLAN routing will be performed by Layer 3 switches.
- OSPF will provide dynamic routing between sites.
- Static routes may be used for specific edge or default-route requirements.
- Routing policies will control permitted network communication.

## 8. Technology Selection

| Technology | Purpose |
|---|---|
| VLAN | Departmental segmentation |
| 802.1Q | VLAN trunking |
| EtherChannel | Link aggregation |
| Rapid PVST+ | Layer 2 loop prevention |
| OSPF | Dynamic routing |
| ACL | Traffic filtering |
| DHCP | Automatic IP assignment |
| NAT/PAT | Address translation |
| SSH | Secure device administration |

## 9. Design Considerations

The architecture is designed to demonstrate enterprise networking principles while remaining implementable in Cisco Packet Tracer.
