# Networking & Security Projects

| Project | Description |
|---------|-------------|
| [Secure Office Network](#secure-office-network-vlan-segmentation-with-acl) | VLANs, trunking, inter-VLAN routing, and an ACL (Cisco Packet Tracer) |
| [Wireshark Traffic Analysis](wireshark-analysis.md) | DNS, TCP handshake, and plaintext HTTP analysis |
| [SOC Lab: Attack & Detection](soc-lab/incident-report.rtf) | Simulated SSH brute-force attack (Kali/Hydra) and detected it via log analysis (Ubuntu Server) |

---
# Secure Office Network: VLAN Segmentation with ACL

Designed and configured a segmented office network in Cisco Packet Tracer.
Guest traffic is blocked from reaching the Servers VLAN using an access control list.

## Topology
- 1 router (Cisco 2911), 1 switch (Cisco 2960), 6 PCs
- 3 VLANs: Staff (10), Guest (20), Servers (30)
- Router-on-a-stick for inter-VLAN routing over an 802.1Q trunk

| VLAN | Name    | Subnet            | Gateway      |
|------|---------|-------------------|--------------|
| 10   | Staff   | 192.168.10.0/24   | 192.168.10.1 |
| 20   | Guest   | 192.168.20.0/24   | 192.168.20.1 |
| 30   | Servers | 192.168.30.0/24   | 192.168.30.1 |

## Security Control
An extended ACL (GUEST-TO-SERVERS) is applied inbound on the Guest
subinterface. It denies Guest to Servers traffic and permits all other traffic.

## Test Results
| Test                      | Expected | Result  |
|---------------------------|----------|---------|
| Staff to Servers          | Allowed  | Success |
| Guest to Staff            | Allowed  | Success |
| Guest to Servers          | Blocked  | Blocked |

## Screenshots
Topology, VLAN table, trunk status, ACL match counts, and ping tests
are included in this repository.

## What I Learned
VLAN segmentation, 802.1Q trunking, inter-VLAN routing, extended ACLs,
and verifying security controls with testing.
