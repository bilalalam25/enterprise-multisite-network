# OSPF Routing Implementation

## Overview

Implemented OSPFv2 across seven Layer 3 devices using independent single-area routing domains at the headquarters and branch office.

## Design

| Parameter | Configuration |
|---|---|
| Process ID | 10 |
| Area | 0 |
| Router IDs | Explicitly assigned using loopback addresses |
| Reference bandwidth | 1000 Mbps |
| Network advertisement | Exact-match wildcard statements |
| Passive interface policy | Passive by default |
| WAN interfaces | Excluded from OSPF |

Traditional network statements were used to accommodate Packet Tracer IOS limitations.

## Sample Configuration

HQ-CORE-01:

```ios
router ospf 10
 router-id 10.10.254.2
 auto-cost reference-bandwidth 1000
 passive-interface default
 no passive-interface f0/1
 no passive-interface f0/2
 no passive-interface g0/1
 no passive-interface g0/2
 network 10.10.255.2 0.0.0.0 area 0
 network 10.10.255.9 0.0.0.0 area 0
 network 10.10.255.13 0.0.0.0 area 0
 network 10.10.255.17 0.0.0.0 area 0
 network 10.10.254.2 0.0.0.0 area 0
```

## Verification

- Eight intra-site connectivity tests passed.
- Automatic failover and route recovery verified.

## Troubleshooting

| Parameter | Details |
|---|---|
| Device | HQ-DIST-01 |
| Issue | Missing OSPF adjacency on G0/2 |
| Root cause | Missing network statement |
| Diagnostic command | `show ip ospf interface` |
| Resolution | `network 10.10.255.22 0.0.0.0 area 0` |
| Result | Adjacency restored |

## Failover Testing

Simulated a backbone link failure by shutting down HQ-R1 G0/0. OSPF automatically removed the unavailable path while maintaining destination reachability through HQ-CORE-02.

Both equal-cost routes were restored after the interface was re-enabled.

[Detailed test results and verification evidence](../testing/03-ospf-routing/)
