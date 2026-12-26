# IMP-004 — VLAN and Trunking Verification

## 1. Testing Objective

Validate VLAN provisioning, trunk operation, same-VLAN communication, MAC address learning and preservation of existing Layer 3 backbone connectivity.

## 2. Test Environment

- Simulator: Cisco Packet Tracer 9.0.1.0858
- Distribution switches: Cisco Catalyst 3560
- Access switches: Cisco Catalyst 2960
- Representative endpoints: 6
- Inter-VLAN routing: Not implemented

## 3. Test Endpoints

| Endpoint | VLAN | IP Address |
|---|---|---|
| HQ-SALES-PC01 | 40 | 10.10.0.10/26 |
| HQ-SALES-PC02 | 40 | 10.10.0.11/26 |
| HQ-HR-PC01 | 10 | 10.10.0.100/27 |
| HQ-IT-PC01 | 30 | 10.10.0.70/27 |
| BR-SALES-PC01 | 40 | 10.20.0.20/28 |
| BR-IT-PC01 | 30 | 10.20.0.5/28 |

## 4. Connectivity Test Results

| Test ID | Source | Destination | Expected | Actual | Status |
|---|---|---|---|---|---|
| L2-01 | HQ-SALES-PC01 | HQ-SALES-PC02 | Success | Success | PASS |
| L2-02 | HQ-SALES-PC02 | HQ-SALES-PC01 | Success | Success | PASS |
| L2-03 | HQ-HR-PC01 | HQ-IT-PC01 | Failure | Failure | PASS |
| L2-04 | HQ-SALES-PC01 | HQ-HR-PC01 | Failure | Failure | PASS |
| L2-05 | BR-SALES-PC01 | BR-IT-PC01 | Failure | Failure | PASS |

**Total tests:** 5  
**Passed:** 5  
**Failed:** 0  
**Test pass rate:** 100%

## 5. Infrastructure Verification

| Verification | Status |
|---|---|
| VLAN database across nine switches | PASS |
| Ten trunk links | PASS |
| Native VLAN consistency | PASS |
| Allowed VLAN lists | PASS |
| VLAN 40 MAC address learning | PASS |
| Existing OSPF connectivity | PASS |
| Configuration persistence | Configurations saved |

## 6. Verification Evidence

### VLAN Database

Verification of departmental VLAN creation and access port assignments.

![VLAN database](01-vlan-database.png)

### Trunk Verification

Verification of trunk operation, native VLAN and allowed VLAN lists.

![Trunk verification](02-trunk-verification.png)

### Same-VLAN Connectivity

Successful communication between Sales endpoints connected to separate headquarters access switches.

![Same-VLAN connectivity](03-same-vlan-connectivity.png)

### Cross-VLAN Negative Test

Expected communication failure between endpoints in different VLANs before inter-VLAN routing is implemented.

![Cross-VLAN test](04-cross-vlan-test.png)

## 7. Conclusion

All five connectivity tests produced their expected results. The tested headquarters Sales VLAN successfully forwards traffic across separate access switches.

Cross-VLAN communication remains unavailable because inter-VLAN routing has not been implemented. These negative tests do not demonstrate ACL-based security enforcement.

Existing OSPF backbone connectivity remains operational.

**Overall result: PASS within the defined testing scope.**
