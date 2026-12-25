# Layer 3 Backbone Implementation

## Overview

Implemented the routed backbone connecting the headquarters, branch and simulated ISP infrastructure.

## Implementation

- Configured 10 point-to-point routed links using /30 subnets.
- Assigned 20 transit IP addresses.
- Configured seven /32 loopback interfaces.
- Enabled IP routing on five multilayer switches.
- Converted designated switch interfaces into routed ports.
- Configured descriptive interface labels.
- Saved configurations using the `write` command.

Address allocations: [IP Addressing Plan](05-ip-addressing-plan.md)

## Sample Configuration

HQ-CORE-01:

```ios
ip routing

interface FastEthernet0/2
 description core01 to r1
 no switchport
 ip address 10.10.255.2 255.255.255.252
 no shutdown

interface Loopback0
 description RID & MGMT
 ip address 10.10.254.2 255.255.255.255
```

## Verification

| Test | Result |
|---|---|
| Point-to-point connectivity | 10/10 passed |
| Loopback configuration | 7/7 configured |
| Multilayer IP routing | 5/5 enabled |
| Configuration persistence | Saved |

[Verification results and CLI evidence](../testing/02-layer3-backbone/)
