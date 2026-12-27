# OSPF Verification and Failover Testing

## Adjacency Verification

| Device | Expected | Established | Result |
|---|---:|---:|---|
| HQ-R1 | 2 | 2 | PASS |
| HQ-CORE-01 | 4 | 4 | PASS |
| HQ-CORE-02 | 4 | 4 | PASS |
| HQ-DIST-01 | 2 | 2 | PASS |
| HQ-DIST-02 | 2 | 2 | PASS |
| BR-R1 | 1 | 1 | PASS |
| BR-DIST-01 | 1 | 1 | PASS |

Total unique adjacencies: 8/8

## OSPF-FAIL-01 — Backbone Link Failure

**Source:** HQ-R1

**Destination:** HQ-DIST-01 (10.10.254.4/32)

**Method:** Administrative shutdown of HQ-R1 G0/0, followed by interface restoration.

**Final result: PASS**

## Verification Evidence

### Before Link Failure

![OSPF ECMP baseline](1-beforelinkfail.png)

### During Link Failure

![OSPF automatic failover](2-afterlinkfail.png)

### After Link Restoration

Both OSPF adjacencies and equal-cost routes were restored.
Three consecutive ping tests achieved 100% success.

## Conclusion

OSPF successfully maintained destination reachability
after a simulated backbone link failure and restored
both equal-cost paths following interface recovery.
