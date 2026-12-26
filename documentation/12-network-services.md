# Network Services Implementation

## Objective

Implement centralized DHCP, DNS, NTP and NAT/PAT services to support enterprise network operations across the headquarters and branch.

## Server Infrastructure

| Server | IP Address | Services |
|---|---|---|
| HQ-SRV-01 | 10.10.0.244/28 | DHCP, DNS |
| HQ-SRV-02 | 10.10.0.245/28 | NTP, Internal HTTP |
| EXT-SRV-01 | 203.0.113.10/24 | External HTTP |

Both internal servers are connected to VLAN 70. The external server is connected to ISP-R1 through the simulated external network.

## DHCP Implementation

Centralized DHCP was configured on HQ-SRV-01 with 12 departmental address pools across both sites.

| Pool | Gateway | Start IP | Prefix | Maximum Clients |
|---|---|---|---|---|
| HQ-HR | 10.10.0.97 | 10.10.0.100 | /27 | 27 |
| HQ-FINANCE | 10.10.0.129 | 10.10.0.132 | /27 | 27 |
| HQ-IT | 10.10.0.65 | 10.10.0.68 | /27 | 27 |
| HQ-SALES | 10.10.0.1 | 10.10.0.4 | /26 | 59 |
| HQ-MGMT | 10.10.0.161 | 10.10.0.164 | /27 | 27 |
| HQ-GUEST | 10.10.0.193 | 10.10.0.196 | /27 | 27 |
| BR-HR | 10.20.0.33 | 10.20.0.34 | /28 | 13 |
| BR-FINANCE | 10.20.0.49 | 10.20.0.50 | /28 | 13 |
| BR-IT | 10.20.0.1 | 10.20.0.2 | /28 | 13 |
| BR-SALES | 10.20.0.17 | 10.20.0.18 | /28 | 13 |
| BR-MGMT | 10.20.0.65 | 10.20.0.66 | /28 | 13 |
| BR-GUEST | 10.20.0.81 | 10.20.0.82 | /28 | 13 |

DHCP relay was configured on departmental SVIs across all three distribution switches.

Representative configuration:

```ios
interface vlan 10
 ip helper-address 10.10.0.244
```

HQ clients receive HSRP virtual IP addresses as their default gateways.

Existing departmental endpoints were migrated from static addressing to DHCP. Network infrastructure and servers retain static addresses.

### Updated Endpoint Addressing

| Endpoint | Previous IP | DHCP-assigned IP |
|---|---|---|
| HQ-HR-PC01 | 10.10.0.100 | 10.10.0.100 |
| HQ-IT-PC01 | 10.10.0.70 | 10.10.0.68 |
| HQ-SALES-PC01 | 10.10.0.10 | 10.10.0.4 |
| HQ-SALES-PC02 | 10.10.0.11 | 10.10.0.5 |
| BR-IT-PC01 | 10.20.0.5 | 10.20.0.2 |
| BR-SALES-PC01 | 10.20.0.20 | 10.20.0.18 |

Earlier implementation screenshots retain the original static addresses as historical testing evidence.

## DNS Implementation

Internal DNS resolution was configured on HQ-SRV-01.

| DNS Record | Type | Address |
|---|---|---|
| dns.abc.example | A | 10.10.0.244 |
| dhcp.abc.example | A | 10.10.0.244 |
| ntp.abc.example | A | 10.10.0.245 |
| intranet.abc.example | A | 10.10.0.245 |
| www.external.example | A | 203.0.113.10 |

DNS resolution and internal HTTP access were verified from both corporate sites.

## NTP Implementation

HQ-SRV-02 provides centralized time synchronization for corporate network infrastructure.

```ios
ntp server 10.10.0.245
```

NTP clients were configured across corporate network devices. Synchronization was verified on representative routers, distribution switches and access switches.

## NAT/PAT Implementation

PAT was implemented on both corporate edge routers using WAN interface overload.

| Router | Inside Interfaces | Outside Interface | Translated Address |
|---|---|---|---|
| HQ-R1 | Gi0/0, Gi0/1 | Gi0/2 | 10.255.0.1 |
| BR-R1 | Gi0/0 | Gi0/1 | 10.255.0.6 |

Extended ACLs exclude inter-site corporate traffic from NAT while permitting translation of other matching outbound traffic.

### HQ-R1

```ios
ip access-list extended NAT-HQ
 deny ip 10.10.0.0 0.0.255.255 10.20.0.0 0.0.255.255
 permit ip 10.10.0.0 0.0.255.255 any

ip nat inside source list NAT-HQ interface GigabitEthernet0/2 overload
```

### BR-R1

```ios
ip access-list extended NAT-BR
 deny ip 10.20.0.0 0.0.255.255 10.10.0.0 0.0.255.255
 permit ip 10.20.0.0 0.0.255.255 any

ip nat inside source list NAT-BR interface GigabitEthernet0/1 overload
```

The NAT ACLs classify traffic for translation and are not applied as interface filtering ACLs.

## Verification Summary

| Component | Tests Passed |
|---|---|
| Server Deployment | 5/5 |
| DHCP | 10/10 |
| DNS | 4/4 |
| NTP | 4/4 |
| NAT/PAT | 10/10 |
| Total | 33/33 |

## Design Limitations

- Centralized services do not have redundant servers.
- DHCP allocation was verified using six representative clients rather than every configured pool.
- NTP authentication is disabled in the simulation.
- Both HQ distribution switches can relay DHCP requests.
- NAT uses private WAN addresses and demonstrates simulated external access rather than public internet connectivity.

Detailed results are available in [IMP-008 Testing](../testing/08-network-services/README.md).
