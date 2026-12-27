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

## Next Phase
Configure inter-VLAN routing and enforce least-privilege access with ACLs. Routing and traffic-policy testing are not yet implemented.
