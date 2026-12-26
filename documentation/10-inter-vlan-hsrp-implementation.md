# Inter-VLAN Routing and HSRP

## Objective

Implement Layer 3 connectivity between departmental VLANs, redundant default gateways at headquarters, remote switch management and dynamic advertisement of VLAN networks through OSPF.

## Implementation Summary

- Configured 16 SVIs across the two HQ distribution switches.
- Configured seven SVIs on the branch distribution switch.
- Implemented eight HSRP groups at headquarters.
- Aligned HSRP active gateways with the intended per-VLAN STP root bridge allocation.
- Configured management IP addresses on six access switches.
- Integrated 15 VLAN networks into the existing OSPF routing domains.
- Verified remote management using SSH.

## HSRP Gateway Allocation

| VLAN | Virtual IP | Active Gateway | Standby Gateway |
|---|---|---|---|
| 10 | 10.10.0.97 | HQ-DIST-01 | HQ-DIST-02 |
| 20 | 10.10.0.129 | HQ-DIST-01 | HQ-DIST-02 |
| 30 | 10.10.0.65 | HQ-DIST-02 | HQ-DIST-01 |
| 40 | 10.10.0.1 | HQ-DIST-01 | HQ-DIST-02 |
| 50 | 10.10.0.161 | HQ-DIST-02 | HQ-DIST-01 |
| 60 | 10.10.0.193 | HQ-DIST-02 | HQ-DIST-01 |
| 70 | 10.10.0.241 | HQ-DIST-02 | HQ-DIST-01 |
| 99 | 10.10.0.225 | HQ-DIST-01 | HQ-DIST-02 |

HSRP priorities of 110 and 100 were configured for preferred active and standby gateways respectively. Preemption was enabled on both distribution switches.

## Representative Configuration

HQ-DIST-01 — VLAN 10:

```ios
interface vlan 10
 description HR-GATEWAY
 ip address 10.10.0.98 255.255.255.224
 standby 10 ip 10.10.0.97
 standby 10 priority 110
 standby 10 preempt
 no shutdown
```

## OSPF Integration

VLAN networks were advertised into OSPF Area 0 using exact-match network statements. Departmental and management SVIs remained passive interfaces.

HQ-R1 successfully learned eight VLAN networks with two equal-cost next hops per network. BR-R1 successfully learned seven VLAN networks through BR-DIST-01.


## Verification

- All ten local connectivity tests passed after corrective action.
- All eight HSRP groups achieved their intended active and standby states.
- All 15 VLAN networks were learned through OSPF.
- SSH access to representative access switches at both sites succeeded.
- Controlled VLAN 10 SVI failure demonstrated HSRP takeover, restored connectivity and successful preemption after recovery.

The HSRP test validates SVI-level gateway redundancy.

Detailed test results are available in [06 Testing](../testing/06-inter-vlan-hsrp/README.md).
