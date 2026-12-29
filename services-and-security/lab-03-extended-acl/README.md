# Lab 3: Extended and Named ACLs

> **Objective:** Allow only the admin PC to use the web server, and block Telnet from Laptop0.

**Skills:** Extended ACL, Named ACL, Filtering near the source

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Extended and Named ACLs topology](images/topology.png)

`ADMIN-ACL`, inbound on Swat Fa0/0, blocks Telnet from 192.168.1.3 to Peshawar, lets only 192.168.1.2 browse the web server, denies web to the rest of that LAN and permits other traffic.

## Theory

### Extended ACL

Checks **protocol, source, destination and port**. Numbers 100-199 and 2000-2699, or a name.

### Rule structure

`permit tcp host 192.168.1.2 host 192.168.3.4 eq www`

action, protocol, source, destination, `eq` port.

### Common ports

| Service | Port |
|---|---|
| FTP | TCP 20, 21 |
| SSH | TCP 22 |
| Telnet | TCP 23 |
| SMTP | TCP 25 |
| DNS | UDP/TCP 53 |
| HTTP | TCP 80 |
| HTTPS | TCP 443 |

### Named ACLs

A name such as `ADMIN-ACL` explains its purpose, and lines can be added or removed individually using sequence numbers.

### Placement and limits

Put an extended ACL **near the source**, so unwanted traffic is dropped early. An interface accepts one ACL per protocol, per direction. Applying a second replaces the first.

### Order matters

Write specific rules before general ones.

### How it flows

```mermaid
flowchart TD
A[Packet enters Swat Fa0/0] --> B{Telnet from .3 to Peshawar?}
B -->|Yes| X[Deny]
B -->|No| C{Web from .2 to server?}
C -->|Yes| P[Permit]
C -->|No| D{Web from 192.168.1.0/24 to server?}
D -->|Yes| X
D -->|No| P
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Peshawar | Fa0/0 | 192.168.3.1 | 255.255.255.0 |  |
| Peshawar | S0/1 | 20.0.0.2 | 255.0.0.0 |  |
| Swat | Fa0/0 | 192.168.1.1 | 255.255.255.0 |  |
| Swat | S0/0 | 10.0.0.1 | 255.0.0.0 |  |
| Dir | Fa0/0 | 192.168.2.1 | 255.255.255.0 |  |
| Dir | S0/0 | 20.0.0.1 | 255.0.0.0 |  |
| Dir | S0/1 | 10.0.0.2 | 255.0.0.0 |  |
| PC0 | NIC | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC2 | NIC | 192.168.3.2 | 255.255.255.0 | 192.168.3.1 |
| Laptop0 | NIC | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 |
| Laptop1 | NIC | 192.168.2.3 | 255.255.255.0 | 192.168.2.1 |
| Laptop2 | NIC | 192.168.3.3 | 255.255.255.0 | 192.168.3.1 |
| Server0 | NIC | 192.168.3.4 | 255.255.255.0 | 192.168.3.1 |

## Configuration steps

Build it from an empty workspace, or open the finished [extended-acl.pkt](extended-acl.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Dir Fa0/0 | Switch1 Fa0/1 |
| Peshawar Fa0/0 | Switch2 Fa0/1 |
| Switch0 Fa0/2 | PC0 Fa0 |
| Switch1 Fa0/2 | PC1 Fa0 |
| Switch2 Fa0/2 | PC2 Fa0 |
| Switch0 Fa0/1 | Swat Fa0/0 |
| Peshawar S0/1 | Dir S0/0 |
| Switch0 Fa0/3 | Laptop0 Fa0 |
| Switch1 Fa0/3 | Laptop1 Fa0 |
| Switch2 Fa0/3 | Laptop2 Fa0 |
| Swat S0/0 | Dir S0/1 |
| Switch2 Fa0/4 | Server0 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.1.2  Mask 255.255.255.0  Gateway 192.168.1.1
- PC1: IP 192.168.2.2  Mask 255.255.255.0  Gateway 192.168.2.1
- PC2: IP 192.168.3.2  Mask 255.255.255.0  Gateway 192.168.3.1
- Laptop0: IP 192.168.1.3  Mask 255.255.255.0  Gateway 192.168.1.1
- Laptop1: IP 192.168.2.3  Mask 255.255.255.0  Gateway 192.168.2.1
- Laptop2: IP 192.168.3.3  Mask 255.255.255.0  Gateway 192.168.3.1
- Server0: IP 192.168.3.4  Mask 255.255.255.0  Gateway 192.168.3.1

**Step 3.** Configure **Peshawar**.

```text
enable
configure terminal
hostname Peshawar

interface FastEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown
exit

interface Serial0/1
 ip address 20.0.0.2 255.0.0.0
 no shutdown
exit

router rip
 version 2
 network 20.0.0.0
 network 192.168.3.0
exit


line vty 0 4
 password ccna
 login
exit

line vty 5 15
 password ccna
 login
exit

end
write memory
```

**Step 4.** Configure **Swat**.

```text
enable
configure terminal
hostname Swat

ip access-list extended ADMIN-ACL
 deny tcp host 192.168.1.3 host 192.168.3.1 eq telnet
 deny tcp host 192.168.1.3 host 20.0.0.2 eq telnet
 permit tcp host 192.168.1.2 host 192.168.3.4 eq www
 deny tcp 192.168.1.0 0.0.0.255 host 192.168.3.4 eq www
 permit ip any any
exit

interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ip access-group ADMIN-ACL in
 no shutdown
exit

interface Serial0/0
 ip address 10.0.0.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router rip
 version 2
 network 10.0.0.0
 network 192.168.1.0
exit

end
write memory
```

**Step 5.** Configure **Dir**.

```text
enable
configure terminal
hostname Dir

interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit

interface Serial0/0
 ip address 20.0.0.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

interface Serial0/1
 ip address 10.0.0.2 255.0.0.0
 no shutdown
exit

router rip
 version 2
 network 10.0.0.0
 network 20.0.0.0
 network 192.168.2.0
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **Laptop0**, run `telnet 192.168.3.1`

Expected: Blocked

**Test 2.** On **Laptop0**, run `browse http://192.168.3.4`

Expected: Blocked

**Test 3.** On **PC0**, run `browse http://192.168.3.4`

Expected: Loads

**Test 4.** On **Swat**, run `show access-lists`

Expected: Match counters increase

## Troubleshooting

If everything is blocked, look for a missing `permit ip any any`. If nothing is blocked, check that the list is applied.

**Common mistakes**

- Creating an ACL but never applying it.
- Applying a second ACL that replaces the first.

---
[Services and Security labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-04-acl-challenge/README.md)
