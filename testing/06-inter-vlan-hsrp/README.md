# Inter-VLAN Routing and HSRP Verification

## Connectivity Tests

| Test ID | Source | Destination | Final Result |
|---|---|---|---|
| IVR-01 | HQ-SALES-PC01 | 10.10.0.1 | PASS |
| IVR-02 | HQ-HR-PC01 | 10.10.0.97 | PASS |
| IVR-03 | HQ-IT-PC01 | 10.10.0.65 | PASS |
| IVR-04 | HQ-HR-PC01 | 10.10.0.70 | PASS |
| IVR-05 | HQ-SALES-PC01 | 10.10.0.100 | PASS |
| IVR-06 | HQ-IT-PC01 | 10.10.0.10 | PASS |
| IVR-07 | BR-SALES-PC01 | 10.20.0.5 | PASS |
| IVR-08 | BR-IT-PC01 | 10.20.0.20 | PASS |
| IVR-09 | HQ-IT-PC01 | 10.10.0.228 | PASS |
| IVR-10 | BR-IT-PC01 | 10.20.0.98 | PASS |

## OSPF Verification

| Device | Expected VLAN Routes | Observed VLAN Routes | Next Hops per VLAN | Result |
|---|---:|---:|---:|---|
| HQ-R1 | 8 | 8 | 2 | PASS |
| BR-R1 | 7 | 7 | 1 | PASS |

## Remote Management Verification

| Test ID | Source | Destination | Result |
|---|---|---|---|
| SSH-01 | HQ-IT-PC01 | HQ-ASW-01 | PASS |
| SSH-02 | BR-IT-PC01 | BR-ASW-01 | PASS |

## HSRP Failover Verification

Test scenario: Administrative shutdown of VLAN 10 SVI on HQ-DIST-01.

| Test ID | Verification | Result |
|---|---|---|
| HSRP-01 | Baseline HR-to-IT connectivity | PASS |
| HSRP-02 | HQ-DIST-02 assumes active gateway role | PASS |
| HSRP-03 | HR-to-IT connectivity after failover | PASS |
| HSRP-04 | HQ-DIST-01 reclaims active role after restoration | PASS |
| HSRP-05 | HR-to-IT connectivity after restoration | PASS |

The virtual gateway remained unchanged at 10.10.0.97. Connectivity was verified following HSRP convergence. Exact convergence time and packet loss during the transition were not measured.

## Evidence

### HSRP Gateway States

![HQ-DIST-01 HSRP](01-hsrp-dist01.png)

![HQ-DIST-02 HSRP](02-hsrp-dist02.png)

### OSPF Routing Tables

![HQ OSPF Routes](03-hq-ospf-routes.png)

![Branch OSPF Routes](04-branch-ospf-routes.png)

### Inter-VLAN Connectivity

![Inter-VLAN Connectivity](05-inter-vlan-connectivity.png)

### Remote SSH Management

![SSH Verification](06-ssh-verification.png)

## Conclusion

All planned functional tests passed. Inter-VLAN routing, HSRP gateway allocation, OSPF route propagation, remote SSH management and representative SVI-level gateway failover were successfully verified.
