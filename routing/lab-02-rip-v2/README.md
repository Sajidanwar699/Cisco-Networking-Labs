# Lab 2: Dynamic Routing with RIP v2

> **Objective:** Connect three LANs using RIP version 2.

**Skills:** RIP v2, Multicast updates

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Dynamic Routing with RIP v2 topology](images/topology.png)

Swat, Dir and Peshawar are joined by serial links, each with a LAN. Remote networks appear as `R` routes, for example `[120/1]`: distance 120, one hop.

## Theory

### Dynamic routing

With a routing protocol, routers tell each other which networks they know, and adjust automatically when something changes.

### Distance vector

RIP is a **distance-vector** protocol: a router knows only the distance (hop count) and direction (next hop) that its neighbour reports, not the whole map.

### Metric

The metric is the number of routers to cross. The maximum is **15**; 16 means unreachable. RIP ignores speed, so it may prefer one slow link over two fast ones.

### Version 1 and version 2

| Feature | v1 | v2 |
|---|---|---|
| Sends subnet mask | No | Yes |
| Updates | Broadcast | Multicast 224.0.0.9 |
| Authentication | No | Yes |

### Timers

Update 30 s, invalid 180 s, hold-down 180 s, flush 240 s. RIP uses UDP port 520.

### Loop prevention

- **Split horizon:** do not advertise a route back out of the interface it came from.
- **Route poisoning:** advertise a failed route with metric 16.
- **Hold-down:** wait before believing a worse route.

### Commands explained

`router rip` starts it. `version 2` selects v2. `network 10.0.0.0` enables RIP on every interface in that classful network. `no auto-summary` stops subnets being combined at classful boundaries.

### How it flows

```mermaid
sequenceDiagram
participant A as Swat
participant B as Dir
participant C as Peshawar
A->>B: 192.168.1.0, 1 hop
B->>C: 192.168.1.0, 2 hops
C->>B: 192.168.3.0, 1 hop
B->>A: 192.168.3.0, 2 hops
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

Build it from an empty workspace, or open the finished [rip-v2.pkt](rip-v2.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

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

**Test 1.** On **PC0**, run `ping 192.168.2.2`

Expected: Replies (reaches the Dir LAN)

**Test 2.** On **PC0**, run `ping 192.168.3.2`

Expected: Replies (reaches the Peshawar LAN)

**Test 3.** On **Swat**, run `show ip route`

Expected: `R` routes for the remote networks

## Troubleshooting

`show ip route rip`, `show ip protocols`, `debug ip rip` (stop with `undebug all`).

**Common mistakes**

- Forgetting `version 2`.
- Forgetting to save with `write memory`.

## Review questions

<details><summary>Why is RIP rarely used today?</summary>

Slow convergence, a 15-hop limit and a metric that ignores bandwidth.

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-03-ospf-single-area/README.md)
