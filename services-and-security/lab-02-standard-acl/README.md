# Lab 2: Standard ACL

> **Objective:** Block PC0 (192.168.1.2) from the Dir LAN, filtering near the destination.

**Skills:** Standard ACL 1, Outbound filtering, Implicit deny

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Standard ACL topology](images/topology.png)

`access-list 1 deny host 192.168.1.2`, then `access-list 1 permit any`, applied outbound on Dir Fa0/0. PC0 loses access to the Dir LAN but still reaches Peshawar.

## Theory

### What an ACL is

An ordered list of **permit** and **deny** rules that a router checks against packets. Uses include security, limiting traffic and selecting addresses for NAT.

### How it is processed

1. Rules are read from the top.
2. The first match decides; the rest are ignored.
3. If nothing matches, the hidden **deny any** drops the packet.

### Standard ACL

Checks only the **source IP address**. Numbers 1-99 and 1300-1999, or a name.

### Wildcard masks

| Wanted | Written as |
|---|---|
| One host | `host 192.168.1.2` |
| A /24 network | `192.168.1.0 0.0.0.255` |
| Everyone | `any` |

### Direction

**Inbound** filters packets entering an interface, before routing. **Outbound** filters packets leaving it, after routing. Think from the router's point of view.

### Placement

Put a standard ACL **near the destination**. Because it sees only the source, placing it near the source could block that host from everything.

### How it flows

```mermaid
flowchart TD
A[Packet leaves Dir Fa0/0] --> B{Source is 192.168.1.2?}
B -->|Yes| C[Deny]
B -->|No| D[Permit]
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

## Configuration steps

Build it from an empty workspace, or open the finished [standard-acl.pkt](standard-acl.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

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

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.1.2  Mask 255.255.255.0  Gateway 192.168.1.1
- PC1: IP 192.168.2.2  Mask 255.255.255.0  Gateway 192.168.2.1
- PC2: IP 192.168.3.2  Mask 255.255.255.0  Gateway 192.168.3.1
- Laptop0: IP 192.168.1.3  Mask 255.255.255.0  Gateway 192.168.1.1
- Laptop1: IP 192.168.2.3  Mask 255.255.255.0  Gateway 192.168.2.1
- Laptop2: IP 192.168.3.3  Mask 255.255.255.0  Gateway 192.168.3.1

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

end
write memory
```

**Step 4.** Configure **Swat**.

```text
enable
configure terminal
hostname Swat

interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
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
access-list 1 deny host 192.168.1.2
access-list 1 permit any

interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 ip access-group 1 out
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

**Test 1.** On **PC0**, run `ping 192.168.2.2`

Expected: Blocked

**Test 2.** On **Laptop0**, run `ping 192.168.2.2`

Expected: Replies

**Test 3.** On **PC0**, run `ping 192.168.3.2`

Expected: Replies

**Test 4.** On **Dir**, run `show access-lists`

Expected: Match counters increase

## Troubleshooting

`show access-lists` shows match counts. `show ip interface fa0/0` shows which list is applied.

**Common mistakes**

- Forgetting `permit any`.
- Applying the ACL in the wrong direction.

## Review questions

<details><summary>What if you only write a deny line?</summary>

Everything is blocked by the hidden deny.

</details>

---
[Services and Security labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-03-extended-acl/README.md)
