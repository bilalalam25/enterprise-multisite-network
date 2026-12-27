# Network Security Verification

## Objective

Verify network access restrictions, secure management access, endpoint security, DHCP snooping and access-layer hardening across the enterprise network.

## 1. Verification Evidence

| Evidence File | Description |
|---|---|
| 01-guest-isolation-acl.png | Guest network access restrictions |
| 02-management-access-acl.png | Restricted SSH management access |
| 03-static-mac-addresses.png | Static secure MAC bindings |
| 04-port-security-violation.png | Port security violation verification |
| 05-sticky-mac-addresses.png | Sticky secure MAC bindings |
| 06-dhcp-snooping-configuration.png | DHCP snooping configuration |
| 07-dhcp-snooping-bindings.png | DHCP snooping binding database |
| 08-dai-configuration.png | DAI VLAN activation |
| 09-dai-interface-trust.png | DAI interface trust settings |
| 10-portfast-bpdu-guard.png | Endpoint spanning-tree security configuration |
| 11-parking-vlan.png | Unused port VLAN assignment |
| 12-unused-port-shutdown.png | Administrative shutdown verification |

## 2. Conclusion

The implemented security controls establish departmental access restrictions, authorized remote management, endpoint MAC security and access-layer hardening.

Functional verification confirmed guest access policies, management restrictions, port security enforcement and legitimate DHCP connectivity.

Configuration verification was completed for DAI and spanning-tree security controls. Full attack-prevention validation is limited to the explicitly tested scenarios.
