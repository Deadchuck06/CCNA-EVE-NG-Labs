
# RIP v2 – Four Router Network Lab (EVE-NG)

## Overview
This lab demonstrates a multi-router network topology configured with RIP Version 2 for dynamic routing. The network consists of four routers (R1, R2, R3, and R4), two switches (SW1 and SW2), and multiple server/client networks.

The lab focuses on routing between different networks and verifying end-to-end connectivity.

## Topology Components
- 4 Cisco routers: R1, R2, R3, R4
- 2 switches: SW1 (Server Switch), SW2 (Client Switch)
- Server-side networks connected through SW1
- Client-side networks connected through SW2
- RIP Version 2 for dynamic route exchange

## Network Design

### Router R1 – Server-Side VLANs
| VLAN | Network | Gateway |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 | 192.168.30.0/24 | 192.168.30.1 |

### Router R2
| Interface | IP Address |
|---|---|
| Ethernet0/0 | 200.20.20.1 |
| Ethernet0/1 | 200.20.10.2 |

### Router R3
| Interface | IP Address |
|---|---|
| Ethernet0/0 | 200.20.30.1 |
| Ethernet0/1 | 200.20.20.2 |

### Router R4 – Client-Side VLANs
| VLAN | Network | Gateway |
|---|---|---|
| VLAN 50 | 192.168.50.0/24 | 192.168.50.1 |
| VLAN 60 | 192.168.60.0/24 | 192.168.60.1 |
| VLAN 70 | 192.168.70.0/24 | 192.168.70.1 |
| VLAN 80 | 192.168.80.0/24 | 192.168.80.1 |

## Routing Protocol
- Routing Protocol: RIP
- Version: RIP Version 2
- Dynamic route exchange between routers
- Network advertisements for connected transit and VLAN networks

## Verification Commands

```cisco
show ip interface brief
show ip protocols
show ip route
show ip route rip
ping <destination-ip>
```

## Troubleshooting Performed
- Verified router interface status.
- Checked RIP configuration and participating interfaces.
- Identified missing RIP network statements.
- Corrected network advertisements on R2 and R4.
- Verified dynamically learned routes.
- Tested end-to-end connectivity between R1 and R4.

## Outcome
Successful end-to-end connectivity between R1 and R4 was achieved after troubleshooting RIP network advertisements and verifying routing tables.

## Tools Used
- EVE-NG
- Cisco IOS
- RIP Version 2
- VLANs
- ICMP Ping

## Author
Disha Walnekar
