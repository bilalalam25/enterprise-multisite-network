# Network Security Implementation

## 1. Overview

The network security implementation for ABC Technologies Pvt. Ltd. introduces departmental access restrictions, secure device management, Layer 2 security controls and access-layer hardening across the Delhi headquarters and Bengaluru branch.

The implementation follows a layered security approach while maintaining legitimate business connectivity.

## 2. Security Controls

| Security Feature | Implementation Scope |
|---|---|
| Extended ACLs | Guest network isolation |
| Standard ACLs | Restricted SSH management access |
| Port Security | 10 endpoint-facing interfaces |
| DHCP Snooping | Six access switches |
| Dynamic ARP Inspection | Six access switches |
| PortFast | Endpoint-facing interfaces |
| BPDU Guard | Endpoint-facing interfaces |
| Parking VLAN | Unused access-switch interfaces |
| Administrative Shutdown | Unused access-switch interfaces |

## 3. Guest Network Isolation

Extended ACLs were implemented on the distribution-layer guest VLAN interfaces.

- HQ-GUEST-IN: Headquarters guest network.
- BR-GUEST-IN: Branch guest network.

The ACLs enforce the following access policies:

- Permit DHCP communication.
- Permit DNS queries to the authorized internal DNS server.
- Restrict access to corporate networks at both sites.
- Restrict access to WAN infrastructure addressing.
- Permit access to simulated external services.

ACLs are applied inbound on VLAN 60 interfaces.

## 4. Secure Management Access

A standard ACL named MGMT-ACCESS was configured on all 13 corporate network devices.

Authorized management networks:

| Location | Authorized Subnet |
|---|---|
| Headquarters IT | 10.10.0.64/27 |
| Branch IT | 10.20.0.0/28 |

The ACL is applied inbound to VTY lines, restricting remote SSH management to authorized IT department networks.

## 5. Port Security

Port security was implemented on all 10 connected endpoint-facing access ports.

| Switch | Interfaces | MAC Learning |
|---|---|---|
| HQ-ASW-01 | Fa0/1 | Static |
| HQ-ASW-02 | Fa0/1 | Static |
| HQ-ASW-03 | Fa0/1 | Static |
| HQ-ASW-04 | Fa0/1,9,17,18 | Sticky |
| BR-ASW-01 | Fa0/13 | Sticky |
| BR-ASW-02 | Fa0/1,19 | Sticky |

Security parameters:

- Maximum secure MAC addresses: 1 per port.
- Violation mode: Restrict.
- Static secure MAC bindings: 3.
- Sticky secure MAC bindings: 7.

The restrict violation mode drops unauthorized traffic while maintaining the operational state of the interface.

Unauthorized endpoint testing confirmed violation detection and successful restoration of authorized endpoint connectivity.

## 6. DHCP Snooping

DHCP snooping was enabled on all six access switches.

Protected VLANs: 10, 20, 30, 40, 50 and 60.

| Parameter | Implementation |
|---|---|
| HQ trusted interfaces | Gi0/1 and Gi0/2 |
| Branch trusted interfaces | Gi0/1 |
| Client-facing interfaces | Untrusted |
| DHCP rate limit | 15 packets per second on connected client ports |
| Option 82 insertion | Disabled |
| Verified DHCP bindings | 8 |

VLANs containing statically addressed servers and network infrastructure were excluded from the selected inspection scope.

DHCP allocation and legitimate client connectivity were verified following deployment.

## 7. Dynamic ARP Inspection

Dynamic ARP Inspection was configured on all six access switches using the DHCP snooping binding database.

- Protected VLANs: 10, 20, 30, 40, 50 and 60.
- Distribution uplinks configured as trusted.
- Endpoint-facing interfaces remain untrusted.
- Static server and network management VLANs excluded.

DAI activation and interface trust settings were verified. Full ARP enforcement validation remains outside the verified simulation results.

## 8. Access-Layer Hardening

PortFast and BPDU Guard were configured on all 10 connected endpoint-facing interfaces.

Unused access-switch interfaces were assigned to VLAN 998 (PARKING), configured in static access mode and administratively disabled.

Distribution uplinks were excluded from endpoint-specific spanning-tree security configurations.

## 9. Implementation Summary

| Metric | Quantity |
|---|---:|
| Corporate devices with management ACLs | 13 |
| Secured access switches | 6 |
| Port security-enabled interfaces | 10 |
| Static secure MAC bindings | 3 |
| Sticky secure MAC bindings | 7 |
| Verified DHCP client bindings | 8 |
| DHCP snooping-enabled VLANs | 6 |
| DAI-enabled VLANs | 6 |
| PortFast and BPDU Guard-enabled interfaces | 10 |
| Disabled unused access-switch interfaces | 136 |

## 10. Validation Scope

Guest access restrictions, authorized SSH access, port security violations, DHCP allocation and DHCP snooping binding creation were functionally tested.

DAI activation, interface trust settings, PortFast, BPDU Guard and unused port hardening were verified through configuration and operational outputs.

Full DAI enforcement, rogue DHCP attack prevention, DHCP rate-limit enforcement and BPDU Guard violation behaviour were not successfully demonstrated through dedicated functional tests.

The implementation represents a simulated enterprise network security deployment using Cisco Packet Tracer.
