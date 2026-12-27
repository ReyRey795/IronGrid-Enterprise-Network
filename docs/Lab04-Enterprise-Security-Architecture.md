# Lab 04 - Enterprise Security Architecture

## Objective
Design a segmented enterprise network that limits unauthorized access and lateral movement between business and application tiers.

## Phase 1: VLAN Segmentation and Switch Hardening

| VLAN | Purpose | Ports |
|---|---|---|
| 10 | Engineering | Fa0/1 |
| 20 | Operations | Fa0/2 |
| 30 | Web DMZ | Fa0/3 |
| 40 | Application | Fa0/4 |
| 50 | Database | Fa0/5 |
| 998 | Unused port isolation | Fa0/6-24, Gi0/2 |
| 999 | Unused native VLAN | None |

## Security Controls Implemented
- Restricted the 802.1Q trunk on Gi0/1 to authorized VLANs.
- Disabled dynamic trunk negotiation.
- Assigned an unused native VLAN to reduce VLAN-hopping risk.
- Disabled unused switch ports and assigned them to an isolated parking VLAN.

## Verification
- show vlan brief: verified VLAN and access-port assignments.
- show interfaces trunk: verified allowed VLANs and forwarding state.
- show interfaces status: verified unused ports are disabled.

## Phase 2: Inter-VLAN Routing

Implemented router-on-a-stick using 802.1Q subinterfaces on Gi0/0.

| VLAN | Subnet | Default gateway | Endpoint |
|---|---|---|---|
| 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 |
| 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.11 |
| 30 | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 |
| 40 | 192.168.40.0/24 | 192.168.40.1 | 192.168.40.10 |
| 50 | 192.168.50.0/24 | 192.168.50.1 | 192.168.50.10 |

### Verification
- All five router subinterfaces were up/up.
- Engineering successfully reached Operations and all three server VLANs.
- WEB-01 reached DB-01 with zero packet loss, demonstrating unrestricted inter-VLAN routing before ACL enforcement.

### Security Finding
VLAN segmentation alone does not restrict routed traffic. Layer 3 access controls are required to enforce least privilege between security zones.

## Phase 3: Database Access Control

Applied extended ACLs to Gi0/0.50 in both directions.

- DB-INGRESS: permits APP-01 TCP destination port 3306 and ICMP echo; denies all other routed traffic toward the database VLAN.
- DB-EGRESS: permits TCP responses from source port 3306 with ACK/RST flags and ICMP echo replies to APP-01; denies other traffic from the database VLAN.

### Test Results
| Test | Expected | Result |
|---|---|---|
| APP-01 pings DB-01 | Allow | Pass |
| WEB-01 pings DB-01 | Deny | Pass |
| Engineering pings DB-01 | Deny | Pass |
| DB-01 initiates ping to APP-01 | Deny | Pass |

ACL counters verified 8 permitted requests, 8 denied requests, 4 permitted replies, and 4 denied outbound packets.

### Limitations
TCP 3306 policy is configured but no real MySQL service was tested. These ACLs are stateless packet filters, not a stateful firewall.

## Next Phase
Enforce access policies for the application and web zones, then document and validate the complete architecture.
