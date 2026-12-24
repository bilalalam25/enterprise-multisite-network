# Business Requirements Document

## 1. Client Information

**Company:** ABC Technologies Pvt. Ltd.

**Industry:** IT Services

**Headquarters:** New Delhi, India

**Branch Office:** Bengaluru, India

**Total Employees:** 120

## 2. Employee Distribution

| Department | Headquarters | Branch |
|---|---:|---:|
| HR | 10 | 5 |
| Finance | 10 | 5 |
| IT | 15 | 10 |
| Sales | 25 | 10 |
| Management | 10 | 5 |
| Guest Network | 10 | 5 |
| **Total** | **80** | **40** |

## 3. Functional Requirements

### - Network Connectivity
All authorized employees must have access to the corporate network.

### - Network Segmentation
Each department must operate within its designated VLAN.

### - Inter-Site Connectivity
Headquarters and branch offices must communicate over a routed WAN connection.

### - IP Address Management
End-user devices must receive IP configuration automatically through DHCP.

### - Internet Connectivity
Corporate users must be able to access external networks through NAT/PAT.

### - Network Administration
Network administrators must have secure remote access to network devices using SSH.

### - Guest Network Isolation
Guest devices must not be permitted to access internal corporate resources.

## 4. Security Requirements

- Restrict unauthorized inter-department communication.
- Protect HR and Finance resources through access control policies.
- Enable switch port security where appropriate.
- Disable unused switch ports.
- Restrict administrative access to authorized management hosts.
- Prevent guest network access to internal resources.

## 5. Availability and Performance Requirements

- Implement appropriate Layer 2 loop prevention.
- Use redundant links where justified by the topology.
- Maintain reliable routing between the two offices.
- Ensure network faults can be identified through documented troubleshooting procedures.
