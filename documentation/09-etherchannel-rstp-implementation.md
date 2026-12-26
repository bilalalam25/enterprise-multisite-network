# IMP-005 — EtherChannel and Rapid PVST+ Implementation

## 1. Objective

Implement Layer 2 redundancy, link aggregation and per-VLAN root bridge distribution within the enterprise network.

## 2. EtherChannel Implementation

A Layer 2 EtherChannel was established between HQ-DIST-01 and HQ-DIST-02.

| Parameter | Configuration |
|---|---|
| Logical interface | Port-channel1 |
| Physical interfaces | Fa0/5 and Fa0/6 |
| Protocol | LACP |
| Negotiation mode | Active-Active |
| Interface mode | Trunk |
| Encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10,20,30,40,50,60,70,99,999 |
| Nominal aggregate bandwidth | 200 Mbps |

### Configuration

```ios
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70,99,999

interface range FastEthernet0/5-6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70,99,999
 channel-group 1 mode active
```

## 3. Rapid PVST+ Implementation

Rapid PVST+ was selected to support per-VLAN spanning-tree instances and rapid convergence.

### HQ Root Bridge Distribution

| VLANs | Primary Root | Secondary Root |
|---|---|---|
| 10,20,40,99,999 | HQ-DIST-01 | HQ-DIST-02 |
| 30,50,60,70 | HQ-DIST-02 | HQ-DIST-01 |

Primary bridge priority: 4096

Secondary bridge priority: 8192

### HQ-DIST-01

```ios
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,40,99,999 priority 4096
spanning-tree vlan 30,50,60,70 priority 8192
```

### HQ-DIST-02

```ios
spanning-tree mode rapid-pvst
spanning-tree vlan 30,50,60,70 priority 4096
spanning-tree vlan 10,20,40,99,999 priority 8192
```

### Branch Design

BR-DIST-01 is designated as the primary root bridge for branch VLANs.

## 4. Troubleshooting

During EtherChannel implementation, both physical member interfaces entered a suspended state.

**Error:**

```text
%EC-5-CANNOT_BUNDLE2: vlan mask is different
```

| Category | Description |
|---|---|
| Issue | EtherChannel member suspension |
| Root cause | VLAN mask incompatibility |
| Corrective action | Created Port-channel1 with matching trunk parameters before adding physical members |
| Result | Both physical interfaces successfully bundled |

## 5. Verification

The following commands were used:

```ios
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
show spanning-tree vlan 30
```

Both distribution switches reported an operational LACP EtherChannel with two bundled interfaces. Representative VLAN root bridge elections and Rapid PVST+ operation were verified.

Verification evidence is available in [Testing](../testing/05-etherchannel-rstp/README.md).

## 6. Implementation Status

- LACP EtherChannel: Operational
- Rapid PVST+: Configured
- Per-VLAN root bridge distribution: Implemented
- Representative root bridge verification: Completed
