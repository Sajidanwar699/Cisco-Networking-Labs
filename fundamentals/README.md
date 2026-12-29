# Networking basics

## What is a network?
Two or more devices that can exchange data. A **LAN** covers a room or building; a **WAN** connects distant sites.

## Devices
| Device | Layer | Job |
|---|---|---|
| Switch | 2 | Forwards frames inside a network using MAC addresses |
| Router | 3 | Moves packets between networks using IP addresses |
| End device | All | PC, laptop or server |

## The OSI model
| Layer | Name | Examples | Data unit |
|---|---|---|---|
| 7 | Application | HTTP, DNS, DHCP | Data |
| 6 | Presentation | Encryption, formats | Data |
| 5 | Session | Managing conversations | Data |
| 4 | Transport | TCP, UDP, ports | Segment |
| 3 | Network | IP, routing | Packet |
| 2 | Data link | Ethernet, MAC, VLANs | Frame |
| 1 | Physical | Cables, signals | Bits |

The **TCP/IP model** groups these into four: Application, Transport, Internet and Network Access.

## IPv4 addresses
An address is 32 bits, written as four numbers from 0 to 255. The **subnet mask** splits it into a network part and a host part.

| Prefix | Mask | Usable hosts |
|---|---|---|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /30 | 255.255.255.252 | 2 |

The first address of a subnet names the network and the last is the broadcast.

### Subnetting example
192.168.1.0/26: each block is 256 - 192 = 64 addresses. The subnets start at .0, .64, .128 and .192. In the first, hosts are .1 to .62 and broadcast is .63.

## MAC addresses and ARP
A MAC address is a 48-bit hardware address used on the local link. **ARP** finds the MAC address that belongs to an IP address.

## TCP and UDP
**TCP** sets up a connection and resends lost data (web, Telnet). **UDP** sends without a connection, with less delay (DHCP, DNS queries, voice).

## Cables in Packet Tracer
| Cable | Use |
|---|---|
| Straight-through | PC to switch, switch to router |
| Crossover | Switch to switch, router to router, PC to PC |
| Serial DCE/DTE | Router WAN links; the DCE end needs `clock rate` |
| Console | Managing a device |

## Cisco command modes
| Prompt | Mode | How to get there |
|---|---|---|
| `Router>` | User | Open the CLI |
| `Router#` | Privileged | `enable` |
| `Router(config)#` | Global configuration | `configure terminal` |
| `Router(config-if)#` | Interface | `interface fa0/0` |

`exit` goes back one level, `end` returns to `Router#` and `write memory` saves.

## Troubleshooting from the bottom up
1. Cables and link lights.
2. `show ip interface brief`.
3. VLANs and trunks.
4. IP address, mask and gateway.
5. `show ip route`.
6. ACLs and services.

---
[All labs](../README.md)
