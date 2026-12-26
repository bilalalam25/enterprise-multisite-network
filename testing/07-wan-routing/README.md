# WAN Routing Verification

## Connectivity Test Results

| Test ID | Source | Destination | Result |
|---|---|---|---|
| WAN-01 | HQ-R1 | 10.255.0.6 | PASS |
| WAN-02 | BR-R1 | 10.255.0.1 | PASS |
| WAN-03 | HQ-HR-PC01 | 10.20.0.5 | PASS |
| WAN-04 | HQ-SALES-PC01 | 10.20.0.20 | PASS |
| WAN-05 | BR-IT-PC01 | 10.10.0.70 | PASS |
| WAN-06 | BR-SALES-PC01 | 10.10.0.100 | PASS |
| WAN-07 | HQ-IT-PC01 | 10.20.0.98 | PASS |
| WAN-08 | BR-IT-PC01 | 10.10.0.228 | PASS |

## Evidence

### ISP Routing Table

![ISP Static Routes](01-isp-routing-table.png)

### OSPF Default Route Propagation

![OSPF Default Route](02-ospf-default-route.png)

### Headquarters-to-Branch Connectivity

![HQ to Branch](03-hq-to-branch.png)

### Branch-to-Headquarters Connectivity

![Branch to HQ](04-branch-to-hq.png)

## Conclusion

All eight connectivity tests passed. Bidirectional inter-site routing and cross-site management network reachability were successfully established through the simulated WAN.

**Final connectivity result: 8/8 PASS.**
