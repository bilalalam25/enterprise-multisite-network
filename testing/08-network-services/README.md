# Network Services Verification

## DHCP Verification

| Test ID | Client | Assigned IP | Result |
|---|---|---|---|
| DHCP-01 | HQ-HR-PC01 | 10.10.0.100 | PASS |
| DHCP-02 | HQ-IT-PC01 | 10.10.0.68 | PASS |
| DHCP-03 | HQ-SALES-PC01 | 10.10.0.4 | PASS |
| DHCP-04 | HQ-SALES-PC02 | 10.10.0.5 | PASS |
| DHCP-05 | BR-IT-PC01 | 10.20.0.2 | PASS |
| DHCP-06 | BR-SALES-PC01 | 10.20.0.18 | PASS |

All six clients received addressing information from the centralized DHCP server.


## Screenshot Evidence

### DHCP Pool Configuration

![DHCP Pools](01-dhcp-pools.png)

### Remote DHCP Allocation

![Branch DHCP Client](02-dhcp-client.png)

### DNS Resolution

![DNS Verification](03-dns-resolution.png)

### Internal Web Access

![Internal Website](04-internal-web-access.png)

### NTP Synchronization

![NTP Status](05-ntp-synchronization.png)

### HQ PAT Translations

![HQ NAT Translations](06-hq-nat-translations.png)

### Branch PAT Translations

![Branch NAT Translations](07-branch-nat-translations.png)

### External Web Access

![External Website](08-external-web-access.png)

## Conclusion

Centralized network services, remote DHCP relay, DNS resolution, representative NTP synchronization, PAT and inter-site NAT exemption were successfully verified.

Testing was performed using representative endpoints and network devices.
