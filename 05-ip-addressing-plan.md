# Enterprise IP Addressing Plan

This document defines the IPv4 addressing strategy for the headquarters, branch office, routed infrastructure, network management interfaces and WAN connections.

Variable Length Subnet Masking (VLSM) is used to allocate address space efficiently while accommodating projected endpoint growth.

## 1. Enterprise Address Allocation

| Location | Reserved Address Block |
|---|---|
| Enterprise private address space | 10.0.0.0/8 |
| New Delhi headquarters | 10.10.0.0/16 |
| Bengaluru branch | 10.20.0.0/16 |
| WAN infrastructure | 10.255.0.0/16 |

### Design Principles

- Non-overlapping site-specific address blocks.
- Consistent VLAN identifiers across locations.
- Approximately 30% projected endpoint growth.
- Dedicated infrastructure and management address ranges.
- /30 subnets for point-to-point routed links.
- /32 addresses for infrastructure loopback interfaces.
- First-hop gateway redundancy at headquarters, subject to simulator support.

## 2. Headquarters VLAN Addressing

| VLAN |     Department     |     Network     |   Subnet Mask   |  Broadcast  |
|------|--------------------|-----------------|-----------------|-------------|
|  10  |         HR         |  10.10.0.96/27  | 255.255.255.224 | 10.10.0.127 |
|  20  |       Finance      |  10.10.0.128/27 | 255.255.255.224 | 10.10.0.159 |
|  30  |         IT         |  10.10.0.64/27  | 255.255.255.224 | 10.10.0.95  |
|  40  |       Sales        |  10.10.0.0/26   | 255.255.255.192 | 10.10.0.63  |
|  50  |     Management     |  10.10.0.160/27 | 255.255.255.224 | 10.10.0.191 |
|  60  |       Guest        |  10.10.0.192/27 | 255.255.255.224 | 10.10.0.223 |
|  70  |      Servers       |  10.10.0.240/28 | 255.255.255.240 | 10.10.0.255 |
|  99  | Network Management |  10.10.0.224/28 | 255.255.255.240 | 10.10.0.239 |

## 3. Headquarters Gateway Allocation

HSRP is proposed to provide default gateway redundancy between the two headquarters distribution switches.

The first usable address is reserved for the virtual gateway, followed by the physical SVI addresses.

| VLAN | Virtual Gateway | HQ-DIST-01  | HQ-DIST-02  |
|------|-----------------|-------------|-------------|
|  10  |   10.10.0.97    | 10.10.0.98  | 10.10.0.99  |
|  20  |   10.10.0.129   | 10.10.0.130 | 10.10.0.131 |
|  30  |   10.10.0.65    | 10.10.0.66  | 10.10.0.67  |
|  40  |   10.10.0.1     | 10.10.0.2   | 10.10.0.3   |
|  50  |   10.10.0.161   | 10.10.0.162 | 10.10.0.163 |
|  60  |   10.10.0.193   | 10.10.0.194 | 10.10.0.195 |
|  70  |   10.10.0.241   | 10.10.0.242 | 10.10.0.243 |
|  99  |   10.10.0.225   | 10.10.0.226 | 10.10.0.227 |

## 4. Headquarters Endpoint Address Ranges

These ranges exclude the reserved gateway addresses.

| VLAN | Available Endpoint Range  |
|------|---------------------------|
|  10  | 10.10.0.100 – 10.10.0.126 |
|  20  | 10.10.0.132 – 10.10.0.158 |
|  30  | 10.10.0.68 – 10.10.0.94   |
|  40  | 10.10.0.4 – 10.10.0.62    |
|  50  | 10.10.0.164 – 10.10.0.190 |
|  60  | 10.10.0.196 – 10.10.0.222 |
|  70  | 10.10.0.244 – 10.10.0.254 |
|  99  | 10.10.0.228 – 10.10.0.238 |

Server and infrastructure addresses will be statically assigned. DHCP scopes will be defined during network services implementation.

## 5. Branch VLAN Addressing

| VLAN |     Department     |    Network    |   Subnet Mask   |  Gateway   |  Broadcast  |
|------|--------------------|---------------|-----------------|------------|-------------|
|  10  |         HR         | 10.20.0.32/28 | 255.255.255.240 | 10.20.0.33 | 10.20.0.47  |
|  20  |      Finance       | 10.20.0.48/28 | 255.255.255.240 | 10.20.0.49 | 10.20.0.63  |
|  30  |         IT         | 10.20.0.0/28  | 255.255.255.240 | 10.20.0.1  | 10.20.0.15  |
|  40  |       Sales        | 10.20.0.16/28 | 255.255.255.240 | 10.20.0.17 | 10.20.0.31  |
|  50  |      Management    | 10.20.0.64/28 | 255.255.255.240 | 10.20.0.65 | 10.20.0.79  |
|  60  |       Guest        | 10.20.0.80/28 | 255.255.255.240 | 10.20.0.81 | 10.20.0.95  |
|  99  | Network Management | 10.20.0.96/29 | 255.255.255.248 | 10.20.0.97 | 10.20.0.103 |

The branch uses a single multilayer switch for inter-VLAN routing. First-hop gateway redundancy is not included in the initial branch design.

## 6. Headquarters Layer 3 Transit Addressing

Reserved block: 10.10.255.0/24

All transit interfaces use subnet mask 255.255.255.252.

|     Subnet      | Device A   | Interface |  IP Address  |  Device B  | Interface | IP Address |
|-----------------|------------|-----------|--------------|------------|-------|----------------|
| 10.10.255.0/30  |    HQ-R1   |   Gi0/0   | 10.10.255.1  | HQ-CORE-01 | Fa0/2 |  10.10.255.2   |
| 10.10.255.4/30  |    HQ-R1   |   Gi0/1   | 10.10.255.5  | HQ-CORE-02 | Fa0/2 |  10.10.255.6   |
| 10.10.255.8/30  | HQ-CORE-01 |   Gi0/1   | 10.10.255.9  | HQ-CORE-02 | Gi0/1 |  10.10.255.10  |
| 10.10.255.12/30 | HQ-CORE-01 |   Gi0/2   | 10.10.255.13 | HQ-DIST-01 | Gi0/1 |  10.10.255.14  |
| 10.10.255.16/30 | HQ-CORE-01 |   Fa0/1   | 10.10.255.17 | HQ-DIST-02 | Gi0/1 |  10.10.255.18  |
| 10.10.255.20/30 | HQ-CORE-02 |   Gi0/2   | 10.10.255.21 | HQ-DIST-01 | Gi0/2 |  10.10.255.22  |
| 10.10.255.24/30 | HQ-CORE-02 |   Fa0/1   | 10.10.255.25 | HQ-DIST-02 | Gi0/2 |  10.10.255.26  |

## 7. Branch Layer 3 Transit Addressing

Reserved block: 10.20.255.0/24

| Device     | Interface |   IP Address   |
|------------|-----------|----------------|
|   BR-R1    |   Gi0/0   | 10.20.255.1/30 |
| BR-DIST-01 |   Gi0/1   | 10.20.255.2/30 |

## 8. WAN Addressing

| Subnet | Device | Interface | IP Address |
|---------------|-------|--------|-----------|
| 10.255.0.0/30 | HQ-R1 | Gi0/2 | 10.255.0.1 |
| 10.255.0.0/30 | ISP-R1 | Gi0/0 | 10.255.0.2 |
| 10.255.0.4/30 | ISP-R1 | Gi0/1 | 10.255.0.5 |
| 10.255.0.4/30 | BR-R1 | Gi0/1 | 10.255.0.6 |

The ISP router represents a simulated private routed WAN service. The WAN does not provide encryption in the initial implementation.

ISP-R1 Gi0/2 is reserved for future simulated external network connectivity.

## 9. Loopback Address Allocation

Loopback interfaces provide stable infrastructure addresses and explicitly assigned OSPF router IDs.

|   Device   | Interface |   IP Address   |
|------------|-----------|----------------|
|   HQ-R1    | Loopback0 | 10.10.254.1/32 |
| HQ-CORE-01 | Loopback0 | 10.10.254.2/32 |
| HQ-CORE-02 | Loopback0 | 10.10.254.3/32 |
| HQ-DIST-01 | Loopback0 | 10.10.254.4/32 |
| HQ-DIST-02 | Loopback0 | 10.10.254.5/32 |
|   BR-R1    | Loopback0 | 10.20.254.1/32 |
| BR-DIST-01 | Loopback0 | 10.20.254.2/32 |

## 10. Access Switch Management Addressing

| Device | Management VLAN | IP Address | Default Gateway |
|-----------|----|----------------------|--------------|
| HQ-ASW-01 | 99 | 10.10.0.228/28 | 10.10.0.225 |
| HQ-ASW-02 | 99 | 10.10.0.229/28 | 10.10.0.225 |
| HQ-ASW-03 | 99 | 10.10.0.230/28 | 10.10.0.225 |
| HQ-ASW-04 | 99 | 10.10.0.231/28 | 10.10.0.225 |
| BR-ASW-01 | 99 | 10.20.0.98/29 | 10.20.0.97 |
| BR-ASW-02 | 99 | 10.20.0.99/29 | 10.20.0.97 |

## 11. Reserved VLANs

| VLAN | Name | IP Addressing |
|------|------|--------------|
| 998 | PARKING | None |
| 999 | NATIVE | None |

These VLANs will not have routed SVIs.

## 12. Design Validation

The addressing plan has been reviewed for:

- Correct subnet boundaries.
- Valid network and broadcast addresses.
- Valid gateway assignments.
- Non-overlapping subnets.
- Projected endpoint capacity.
- Dedicated infrastructure addressing.
- Consistent site-specific address allocation.
