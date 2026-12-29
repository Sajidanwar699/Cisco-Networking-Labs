# Lab 8: Route Redistribution between OSPF and EIGRP

> **Objective:** Exchange routes between an EIGRP AS 1 domain and an OSPF area 0 domain through one border router, tested end to end with a PC LAN on each side.

**Skills:** Redistribution, Seed metric, External routes

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Route Redistribution between OSPF and EIGRP topology](images/topology.png)

The router named `Redistribution` runs both. PCs at each side (80.0.0.0/8 and 70.0.0.0/8) prove the exchange. Look for `D EX` on EIGRP routers and `O E2` on OSPF routers.

## Theory

### Why

Organisations often run more than one protocol, after a merger or with mixed equipment. Each protocol ignores the other's routes unless a border router **redistributes** them.

### The metric problem

Protocols measure differently: OSPF uses cost, EIGRP uses bandwidth and delay. Imported routes need a starting value, the **seed metric**.

### Into EIGRP

`redistribute ospf 1 metric 10000 100 255 1 1500`

| Value | Meaning |
|---|---|
| 10000 | Bandwidth in kb/s |
| 100 | Delay in tens of microseconds |
| 255 | Reliability (255 is best) |
| 1 | Load (1 is lowest) |
| 1500 | MTU in bytes |

Without a metric, EIGRP imports nothing from OSPF.

### Into OSPF

`redistribute eigrp 1 subnets`

`subnets` includes subnetted networks. The default metric is 20 and the type is **E2**, whose cost stays the same across OSPF. **E1** adds the internal cost.

### Risks

With two or more border routers, routes can be fed back into their source, causing loops or poor paths. Route filters and tags prevent this.

### How it flows

```mermaid
flowchart LR
A[EIGRP AS 1] <--> B[Border router<br/>redistributes both ways] <--> C[OSPF area 0]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R2EIGRP | Loopback0 | 192.168.1.1 | 255.255.255.0 |  |
| R2EIGRP | Fa0/0 | 80.1.1.1 | 255.0.0.0 |  |
| R2EIGRP | S0/0 | 12.1.1.2 | 255.0.0.0 |  |
| R1EIGRP | Loopback0 | 192.168.2.2 | 255.255.255.0 |  |
| R1EIGRP | S0/0 | 12.1.1.1 | 255.0.0.0 |  |
| R1EIGRP | S0/1 | 25.1.1.1 | 255.0.0.0 |  |
| Redistribution | Loopback0 | 192.168.5.5 | 255.255.255.0 |  |
| Redistribution | S0/0 | 53.1.1.1 | 255.0.0.0 |  |
| Redistribution | S0/1 | 25.1.1.2 | 255.0.0.0 |  |
| R2OSPF | Loopback0 | 192.168.4.4 | 255.255.255.0 |  |
| R2OSPF | Fa0/0 | 70.1.1.1 | 255.0.0.0 |  |
| R2OSPF | S0/1 | 34.1.1.2 | 255.0.0.0 |  |
| R1OSPF | Loopback0 | 192.168.3.3 | 255.255.255.0 |  |
| R1OSPF | S0/0 | 53.1.1.2 | 255.0.0.0 |  |
| R1OSPF | S0/1 | 34.1.1.1 | 255.0.0.0 |  |
| PC2 | NIC | 80.1.1.2 | 255.0.0.0 | 80.1.1.1 |
| PC3 | NIC | 70.1.1.2 | 255.0.0.0 | 70.1.1.1 |

## Configuration steps

Build it from an empty workspace, or open the finished [route-redistribution.pkt](route-redistribution.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| R1EIGRP S0/1 | Redistribution S0/1 |
| Redistribution S0/0 | R1OSPF S0/0 |
| R1OSPF S0/1 | R2OSPF S0/1 |
| R2EIGRP S0/0 | R1EIGRP S0/0 |
| R2EIGRP Fa0/0 | Switch0 Fa0/1 |
| Switch0 Fa0/2 | PC2 Fa0 |
| R2OSPF Fa0/0 | Switch1 Fa0/1 |
| Switch1 Fa0/2 | PC3 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC2: IP 80.1.1.2  Mask 255.0.0.0  Gateway 80.1.1.1
- PC3: IP 70.1.1.2  Mask 255.0.0.0  Gateway 70.1.1.1

**Step 3.** Configure **R2EIGRP**.

```text
enable
configure terminal
hostname R2EIGRP

interface Loopback0
 ip address 192.168.1.1 255.255.255.0
exit

interface FastEthernet0/0
 ip address 80.1.1.1 255.0.0.0
 no shutdown
exit

interface Serial0/0
 ip address 12.1.1.2 255.0.0.0
 clock rate 64000
 no shutdown
exit

router eigrp 1
 network 12.0.0.0
 network 192.168.1.0
 network 80.0.0.0
 auto-summary
exit

end
write memory
```

**Step 4.** Configure **R1EIGRP**.

```text
enable
configure terminal
hostname R1EIGRP

interface Loopback0
 ip address 192.168.2.2 255.255.255.0
exit

interface Serial0/0
 ip address 12.1.1.1 255.0.0.0
 no shutdown
exit

interface Serial0/1
 ip address 25.1.1.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router eigrp 1
 network 12.0.0.0
 network 25.0.0.0
 network 192.168.2.0
 auto-summary
exit

end
write memory
```

**Step 5.** Configure **Redistribution**.

```text
enable
configure terminal
hostname Redistribution

interface Loopback0
 ip address 192.168.5.5 255.255.255.0
exit

interface Serial0/0
 ip address 53.1.1.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

interface Serial0/1
 ip address 25.1.1.2 255.0.0.0
 no shutdown
exit

router eigrp 1
 network 25.0.0.0
 network 53.0.0.0
 network 192.168.5.0
 auto-summary
 redistribute ospf 1 metric 10000 100 255 1 1500
exit

router ospf 1
 redistribute eigrp 1 subnets
 network 53.1.1.1 0.0.0.0 area 0
 network 192.168.5.5 0.0.0.0 area 0
exit

end
write memory
```

**Step 6.** Configure **R2OSPF**.

```text
enable
configure terminal
hostname R2OSPF

interface Loopback0
 ip address 192.168.4.4 255.255.255.0
exit

interface FastEthernet0/0
 ip address 70.1.1.1 255.0.0.0
 no shutdown
exit

interface Serial0/1
 ip address 34.1.1.2 255.0.0.0
 no shutdown
exit

router ospf 1
 network 34.1.1.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
 network 70.0.0.0 0.255.255.255 area 0
exit

end
write memory
```

**Step 7.** Configure **R1OSPF**.

```text
enable
configure terminal
hostname R1OSPF

interface Loopback0
 ip address 192.168.3.3 255.255.255.0
exit

interface Serial0/0
 ip address 53.1.1.2 255.0.0.0
 no shutdown
exit

interface Serial0/1
 ip address 34.1.1.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router ospf 1
 network 34.0.0.0 0.255.255.255 area 0
 network 53.0.0.0 0.255.255.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC2**, run `ping 70.1.1.2`

Expected: Replies (EIGRP LAN to OSPF LAN)

**Test 2.** On **R2EIGRP**, run `show ip route`

Expected: `D EX` routes for OSPF networks

**Test 3.** On **R2OSPF**, run `show ip route`

Expected: `O E2` routes for EIGRP networks

## Troubleshooting

**Common mistakes**

- Leaving out the EIGRP metric, so nothing is imported.

## Review questions

<details><summary>What is the router called in OSPF terms?</summary>

An ASBR.

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md)
