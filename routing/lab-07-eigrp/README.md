# Lab 7: EIGRP on a Four-Router Square

> **Objective:** Run EIGRP AS 100 across four routers with two paths between LANs.

**Skills:** EIGRP, passive-interface, auto-summary

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![EIGRP on a Four-Router Square topology](images/topology.png)

Four routers in AS 100 form a square, giving two paths between LANs. All links to other routers are active.

## Theory

### Overview

An advanced distance-vector protocol from Cisco (published as RFC 7868). Administrative distance 90 internal and 170 external, IP protocol 88, multicast 224.0.0.10.

### Neighbours

Hellos are sent every 5 seconds on LANs, with a 15 second hold time. The **AS number** and K values must match and the routers must share a subnet.

### Metric

By default it uses the slowest **bandwidth** on the path and the total **delay**. Reliability and load are not used unless K values are changed.

### Three tables

Neighbour, topology and routing.

### DUAL

| Term | Meaning |
|---|---|
| Feasible distance | This router's best total metric |
| Reported distance | The neighbour's own metric to the network |
| Successor | The best next hop |
| Feasible successor | A backup whose reported distance is lower than the feasible distance |

That last condition guarantees the backup has no loop, so it can be used at once.

### Passive interfaces

`passive-interface` stops hellos, so no neighbour forms, though the network is still advertised. Use it on LANs, never on router-to-router links.

### How it flows

```mermaid
flowchart LR
A[Hello] --> B[Neighbour table] --> C[Topology table] -->|DUAL| D[Routing table<br/>successor]
C -.-> E[Feasible successor<br/>backup]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Router0 | Fa0/0 | 192.168.1.2 | 255.255.255.0 |  |
| Router0 | Fa4/0 | 10.0.0.1 | 255.255.255.0 |  |
| Router0 | Fa5/0 | 20.0.0.1 | 255.255.255.0 |  |
| Router1 | Fa0/0 | 192.168.2.2 | 255.255.255.0 |  |
| Router1 | Fa4/0 | 10.0.0.2 | 255.255.255.0 |  |
| Router1 | Fa5/0 | 30.0.0.1 | 255.255.255.0 |  |
| Router2 | Fa0/0 | 192.168.3.2 | 255.255.255.0 |  |
| Router2 | Fa4/0 | 40.0.0.1 | 255.255.255.0 |  |
| Router2 | Fa5/0 | 20.0.0.2 | 255.255.255.0 |  |
| Router3 | Fa0/0 | 192.168.4.2 | 255.255.255.0 |  |
| Router3 | Fa4/0 | 40.0.0.2 | 255.255.255.0 |  |
| Router3 | Fa5/0 | 30.0.0.2 | 255.255.255.0 |  |
| PC0 | NIC | 192.168.1.1 | 255.255.255.0 | 192.168.1.2 |
| PC1 | NIC | 192.168.2.1 | 255.255.255.0 | 192.168.2.2 |
| PC2 | NIC | 192.168.3.1 | 255.255.255.0 | 192.168.3.2 |
| PC3 | NIC | 192.168.4.1 | 255.255.255.0 | 192.168.4.2 |

## Configuration steps

Build it from an empty workspace, or open the finished [eigrp.pkt](eigrp.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Router0 Fa4/0 | Router1 Fa4/0 |
| Router0 Fa5/0 | Router2 Fa5/0 |
| Router1 Fa5/0 | Router3 Fa5/0 |
| Router2 Fa4/0 | Router3 Fa4/0 |
| PC0 Fa0 | Router0 Fa0/0 |
| PC2 Fa0 | Router2 Fa0/0 |
| Router3 Fa0/0 | PC3 Fa0 |
| Router1 Fa0/0 | PC1 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.1.1  Mask 255.255.255.0  Gateway 192.168.1.2
- PC1: IP 192.168.2.1  Mask 255.255.255.0  Gateway 192.168.2.2
- PC2: IP 192.168.3.1  Mask 255.255.255.0  Gateway 192.168.3.2
- PC3: IP 192.168.4.1  Mask 255.255.255.0  Gateway 192.168.4.2

**Step 3.** Configure **Router0**.

```text
enable
configure terminal

interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
exit

interface FastEthernet4/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
exit

interface FastEthernet5/0
 ip address 20.0.0.1 255.255.255.0
 no shutdown
exit

router eigrp 100
 network 10.0.0.0
 network 192.168.1.0
 network 20.0.0.0
 no auto-summary
exit

end
write memory
```

**Step 4.** Configure **Router1**.

```text
enable
configure terminal

interface FastEthernet0/0
 ip address 192.168.2.2 255.255.255.0
 no shutdown
exit

interface FastEthernet4/0
 ip address 10.0.0.2 255.255.255.0
 no shutdown
exit

interface FastEthernet5/0
 ip address 30.0.0.1 255.255.255.0
 no shutdown
exit

router eigrp 100
 network 10.0.0.0
 network 30.0.0.0
 network 192.168.2.0
 no auto-summary
exit

end
write memory
```

**Step 5.** Configure **Router2**.

```text
enable
configure terminal

interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.0
 no shutdown
exit

interface FastEthernet4/0
 ip address 40.0.0.1 255.255.255.0
 no shutdown
exit

interface FastEthernet5/0
 ip address 20.0.0.2 255.255.255.0
 no shutdown
exit

router eigrp 100
 passive-interface default
 no passive-interface FastEthernet5/0
 network 20.0.0.0
 network 40.0.0.0
 network 192.168.3.0
 no auto-summary
 no passive-interface FastEthernet4/0
exit

end
write memory
```

**Step 6.** Configure **Router3**.

```text
enable
configure terminal

interface FastEthernet0/0
 ip address 192.168.4.2 255.255.255.0
 no shutdown
exit

interface FastEthernet4/0
 ip address 40.0.0.2 255.255.255.0
 no shutdown
exit

interface FastEthernet5/0
 ip address 30.0.0.2 255.255.255.0
 no shutdown
exit

router eigrp 100
 network 192.168.4.0
 network 30.0.0.0
 network 40.0.0.0
 no auto-summary
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **Router2**, run `show ip eigrp neighbors`

Expected: Router0 and Router3

**Test 2.** On **PC2**, run `tracert 192.168.4.1`

Expected: Goes directly from Router2 to Router3

## Troubleshooting

`show ip eigrp neighbors`, `show ip eigrp topology`, `show ip route eigrp` (routes marked `D`).

**Common mistakes**

- Different AS numbers.
- Making a router-to-router link passive.

## Review questions

<details><summary>Why the letter D?</summary>

It refers to DUAL.

</details>

<details><summary>What does `no auto-summary` do?</summary>

Keeps the real subnet masks.

</details>

> Topology based on a lab from [www.ipcisco.com](https://www.ipcisco.com).

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-08-route-redistribution/README.md)
