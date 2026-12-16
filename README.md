# CCNA-Netwroking-Labs
# Lab 01 – Basic Enterprise Network

## Project Overview

Designed, configured, and troubleshot a small enterprise network using Cisco Packet Tracer. The network provides connectivity between Administration and IT departments using Cisco routers and Layer 2 switches.

## Project Objectives

- Build a hierarchical network topology.
- Configure Cisco IOS devices.
- Implement static IPv4 addressing.
- Configure switch management interfaces.
- Verify network connectivity.
- Troubleshoot Layer 2 and Layer 3 connectivity issues.

## Equipment

| Equipment | Quantity |
|---|---:|
| Cisco 2911 Router | 1 |
| Cisco 2960 Switch | 3 |
| End-user Workstations | 4 |

## IP Addressing

| Device | IP Address |
|---|---|
| R1 | 192.168.1.1 |
| SW-CORE-01 | 192.168.1.2 |
| SW-ADMIN-01 | 192.168.1.3 |
| SW-IT-01 | 192.168.1.4 |
| ADMIN-PC01 | 192.168.1.10 |
| ADMIN-PC02 | 192.168.1.11 |
| IT-PC01 | 192.168.1.12 |
| IT-PC02 | 192.168.1.13 |

Subnet Mask: 255.255.255.0

Default Gateway: 192.168.1.1

## Skills Demonstrated

- Cisco IOS configuration
- IPv4 addressing and subnetting
- Switch Virtual Interfaces (SVIs)
- Ethernet switching
- ARP and MAC address tables
- ICMP connectivity testing
- Network troubleshooting
- Configuration management

## Troubleshooting

### Incident 1 – Incorrect Router IP Address

**Issue:** The core switch was unable to communicate with the router.

**Root Cause:** The router interface was incorrectly configured with 132.168.1.1 instead of 192.168.1.1.

**Resolution:** Corrected the router interface IP address and verified connectivity.

### Incident 2 – Duplicate IP Address Warning

**Issue:** The core switch reported a duplicate IP address and experienced intermittent connectivity.

**Investigation:**

- Examined MAC address tables.
- Verified device IP configurations.
- Reviewed router ARP entries.
- Identified the MAC address associated with the duplicate IP warning.

**Outcome:** Verified unique current IP-to-MAC mappings and restored successful bidirectional connectivity. The exact historical cause of the conflict was not conclusively established.

## Verification Commands

- `show ip interface brief`
- `show mac address-table`
- `show ip arp`
- `ping`
- `copy running-config startup-config`

## Results

Successfully established network connectivity, verified router-to-core communication with 100% ICMP success, and investigated addressing conflicts.

## Future Improvements

- VLAN segmentation
- 802.1Q trunking
- Inter-VLAN routing
- DHCP and DNS
- Spanning Tree Protocol
- EtherChannel
- Network security
- OSPF routing

## Tools Used

- Cisco Packet Tracer
- Cisco IOS
- GitHub

## Author

Alexander Dean

CompTIA A+ | Network+ | Security+ | CCNA Candidate

**Author **
Alexander Dean
CompTIA A+ | Network+ | Security+ | CCNA Candidate 
