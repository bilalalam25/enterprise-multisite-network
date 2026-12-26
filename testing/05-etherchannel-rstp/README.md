# EtherChannel and Rapid PVST+ Verification

## 1. Test Objective

Verify EtherChannel aggregation, trunk configuration, Rapid PVST+ operation and representative root bridge elections.

## 2. Test Results

| Test ID | Test Description | Result |
|---|---|---|
| EC-01 | LACP aggregation on HQ-DIST-01 | PASS |
| EC-02 | LACP aggregation on HQ-DIST-02 | PASS |
| EC-03 | Both physical members bundled | PASS |
| EC-04 | Port-channel1 trunk configuration | PASS |
| STP-01 | Rapid PVST+ on tested HQ switches | PASS |
| STP-02 | HQ-DIST-01 root election for VLAN 10 | PASS |
| STP-03 | HQ-DIST-02 root election for VLAN 30 | PASS |

## 3. EtherChannel Verification

Both HQ distribution switches reported:

```text
Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Fa0/5(P) Fa0/6(P)
```

- S — Layer 2 EtherChannel
- U — In use
- P — Successfully bundled physical interface

## 4. Verification Evidence

### EtherChannel — HQ-DIST-01

![EtherChannel DIST-01](01-etherchannel-dist01.png)

### EtherChannel — HQ-DIST-02

![EtherChannel DIST-02](02-etherchannel-dist02.png)

### Rapid PVST+ — VLAN 10

![VLAN 10 Root Bridge](03-rstp-vlan10.png)

### Rapid PVST+ — VLAN 30

![VLAN 30 Root Bridge](04-rstp-vlan30.png)

## 5. Conclusion

LACP aggregation, trunk configuration and representative Rapid PVST+ root bridge elections were successfully verified.
