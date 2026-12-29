# Lab 3: Single-Area OSPF

> **Objective:** Connect two LANs over three routers with OSPF process 10, area 0.

**Skills:** OSPF, Wildcard masks, Area 0

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Single-Area OSPF topology](images/topology.png)

`router ospf 10` runs on Islamabad, Peshawar and Lahore with all links in area 0. The process number is local and need not match between routers; the area number must.

## Theory

### Link-state routing

Each OSPF router describes its own links in **LSAs** (Link State Advertisements). These are flooded to all routers in the area, so everyone holds the same map (**LSDB**). Each router runs Dijkstra's **SPF algorithm** to find the shortest paths.

### Facts

Open standard, administrative distance 110, IP protocol 89, multicast 224.0.0.5 and 224.0.0.6.

### The three tables

| Table | Command |
|---|---|
| Neighbours | `show ip ospf neighbor` |
| Link-state database | `show ip ospf database` |
| Routing | `show ip route ospf` |

### Becoming neighbours

States: Down, Init, 2-Way, ExStart, Exchange, Loading, **Full**. Both ends must agree on area, subnet, hello/dead timers (10 and 40 seconds by default on these links), authentication and area type, and have different Router IDs.

### Router ID

Chosen in this order: the `router-id` command, the highest loopback address, the highest active interface address.

### Cost

Cost = 100 Mb/s divided by interface bandwidth, with a minimum of 1. A 1.544 Mb/s serial link costs 64. The lowest total wins.

### DR and BDR

On a shared Ethernet segment a **Designated Router** and a backup reduce the number of adjacencies. Serial point-to-point links have none.

### Wildcard masks

Subtract the subnet mask from 255.255.255.255. /24 gives 0.0.0.255. A 0 bit means "must match", a 1 bit means "ignore".

### How it flows

```mermaid
flowchart LR
A[Down] --> B[Init] --> C[2-Way] --> D[ExStart] --> E[Exchange] --> F[Loading] --> G[Full]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |
| Islamabad | Fa0/1 | 192.168.1.1 | 255.255.255.0 |  |
| Islamabad | S0/0 | 192.168.2.1 | 255.255.255.0 |  |
| Peshawar | S0/0 | 192.168.3.1 | 255.255.255.0 |  |
| Peshawar | S0/1 | 192.168.2.2 | 255.255.255.0 |  |
| Lahore | Fa0/1 | 192.168.4.1 | 255.255.255.0 |  |
| Lahore | S0/1 | 192.168.3.2 | 255.255.255.0 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [ospf-single-area.pkt](ospf-single-area.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Islamabad S0/0 | Peshawar S0/1 |
| Peshawar S0/0 | Lahore S0/1 |
| PC0 Fa0 | Switch0 Fa0/1 |
| Switch0 Fa0/2 | Islamabad Fa0/1 |
| Lahore Fa0/1 | Switch1 Fa0/2 |
| Switch1 Fa0/1 | PC1 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.1.10  Mask 255.255.255.0  Gateway 192.168.1.1
- PC1: IP 192.168.4.10  Mask 255.255.255.0  Gateway 192.168.4.1

**Step 3.** Configure **Islamabad**.

```text
enable
configure terminal
hostname Islamabad

interface FastEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

interface Serial0/0
 ip address 192.168.2.1 255.255.255.0
 clock rate 64000
 no shutdown
exit

router ospf 10
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
exit

end
write memory
```

**Step 4.** Configure **Peshawar**.

```text
enable
configure terminal
hostname Peshawar

interface Serial0/0
 ip address 192.168.3.1 255.255.255.0
 clock rate 64000
 no shutdown
exit

interface Serial0/1
 ip address 192.168.2.2 255.255.255.0
 no shutdown
exit

router ospf 10
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
exit

end
write memory
```

**Step 5.** Configure **Lahore**.

```text
enable
configure terminal
hostname Lahore

interface FastEthernet0/1
 ip address 192.168.4.1 255.255.255.0
 no shutdown
exit

interface Serial0/1
 ip address 192.168.3.2 255.255.255.0
 no shutdown
exit

router ospf 10
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC0**, run `ping 192.168.4.10`

Expected: Replies

**Test 2.** On **Peshawar**, run `show ip ospf neighbor`

Expected: Two neighbours in FULL state

## Troubleshooting

**Common mistakes**

- Writing a subnet mask where a wildcard mask belongs.
- Area numbers that differ on the two ends of a link.

## Review questions

<details><summary>What is flooded?</summary>

LSAs, not routing tables.

</details>

<details><summary>Neighbour stuck in ExStart?</summary>

Often an MTU mismatch.

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-04-ospf-multi-area/README.md)
