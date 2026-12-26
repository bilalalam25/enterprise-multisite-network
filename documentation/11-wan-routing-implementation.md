# Inter-site WAN Routing

## Objective

Establish bidirectional Layer 3 connectivity between the Delhi headquarters and Bengaluru branch through a simulated service provider network.

## WAN Addressing

| Device | Interface | IP Address |
|---|---|---|
| HQ-R1 | Gi0/2 | 10.255.0.1/30 |
| ISP-R1 | Gi0/0 | 10.255.0.2/30 |
| ISP-R1 | Gi0/1 | 10.255.0.5/30 |
| BR-R1 | Gi0/1 | 10.255.0.6/30 |

## Routing Design

- Static default routes on both corporate edge routers.
- Static summary routes on the ISP router.
- OSPF default route propagation within each corporate site.
- Independent internal OSPF routing domains.
- Null0 summary routes to prevent routing loops for unused internal address space.

## Implementation

### ISP-R1

```ios
ip route 10.10.0.0 255.255.0.0 10.255.0.1
ip route 10.20.0.0 255.255.0.0 10.255.0.6
```

### HQ-R1

```ios
ip route 0.0.0.0 0.0.0.0 10.255.0.2
ip route 10.10.0.0 255.255.0.0 Null0 254
router ospf 10
 default-information originate
```

### BR-R1

```ios
ip route 0.0.0.0 0.0.0.0 10.255.0.5
ip route 10.20.0.0 255.255.0.0 Null0 254
router ospf 10
 default-information originate
```

## Verification

All eight WAN connectivity tests passed, demonstrating bidirectional communication between corporate edge routers, departmental endpoints and management networks across both sites.

## Design Limitations

The WAN represents a simulated private routed service. Encryption and site-to-site VPN functionality are outside the current implementation scope. The ISP router and corporate edge routers remain single points of failure.

Detailed verification results are available in [IMP-007 Testing](../testing/07-wan-routing/README.md).
