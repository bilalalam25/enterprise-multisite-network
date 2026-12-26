# VLAN and Trunking Implementation

## 1. Objective

Implement departmental VLAN segmentation and IEEE 802.1Q trunking across the Delhi headquarters and Bengaluru branch of ABC Technologies Pvt. Ltd.

## 2. Implementation Summary

| Parameter | Implementation |
|---|---|
| Distribution switches | 3 |
| Access switches | 6 |
| Trunk links | 10 |
| VLAN provisioning | Manual |
| Trunk encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Reserved parking VLAN | 998 |
| Inter-VLAN routing | Deferred to IMP-006 |

## 3. VLAN Database

| VLAN ID | VLAN Name | Headquarters | Branch |
|---|---|---|---|
| 10 | HR | Yes | Yes |
| 20 | FINANCE | Yes | Yes |
| 30 | IT | Yes | Yes |
| 40 | SALES | Yes | Yes |
| 50 | MANAGEMENT | Yes | Yes |
| 60 | GUEST | Yes | Yes |
| 70 | SERVERS | Yes | No |
| 99 | NET-MGMT | Yes | Yes |
| 998 | PARKING | Yes | Yes |
| 999 | NATIVE | Yes | Yes |

## 4. Trunk Interface Allocation

| Device | Interfaces |
|---|---|
| HQ-DIST-01 | Fa0/1–4 |
| HQ-DIST-02 | Fa0/1–4 |
| HQ-ASW-01 | Gi0/1–2 |
| HQ-ASW-02 | Gi0/1–2 |
| HQ-ASW-03 | Gi0/1–2 |
| HQ-ASW-04 | Gi0/1–2 |
| BR-DIST-01 | Fa0/1–2 |
| BR-ASW-01 | Gi0/1 |
| BR-ASW-02 | Gi0/1 |

### Allowed VLAN Lists

- Headquarters: 10,20,30,40,50,60,70,99,999
- Branch: 10,20,30,40,50,60,99,999

VLAN 1 and VLAN 998 are excluded from the configured trunk allowed lists.

## 5. Representative Configuration

### Headquarters Access Switch Trunk

```ios
interface range GigabitEthernet0/1-2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70,99,999
 no shutdown
```

### Departmental Access Port

```ios
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 40
```

## 6. Design Rationale

- Departmental VLANs establish separate Layer 2 broadcast domains.
- Explicit trunk allowed lists restrict unnecessary VLAN propagation.
- A dedicated native VLAN separates untagged trunk traffic from departmental VLANs.
- VLAN 998 is reserved for unused switch ports.
- Redundant headquarters uplinks provide the foundation for subsequent spanning-tree optimization and failover testing.
- Existing Layer 3 backbone interfaces remain unchanged.

## 7. Verification

The following commands were used to validate the implementation:

```ios
show vlan brief
show interfaces trunk
show interfaces switchport
show mac address-table dynamic
show spanning-tree
show ip ospf neighbor
```

All five endpoint connectivity tests produced their expected results. Existing OSPF connectivity was verified following implementation.

## 9. Testing Evidence

Detailed connectivity results and verification screenshots are available in the [VLAN and Trunking Testing Report](../testing/04-vlan-trunking/README.md).
