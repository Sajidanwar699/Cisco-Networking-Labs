# Lab 1: Static Routing Without a Routing Protocol

> **Objective:** Connect three LANs using connected and static routes only.

**Skills:** IPv4 addressing, Serial DCE clocking, Static routes

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Static Routing Without a Routing Protocol topology](images/topology.png)

Swat, Dir and Peshawar each get routes to the networks they are not connected to. Traffic between the Swat and Peshawar LANs passes through Dir.

## Theory

### What is routing?

Routing is how a packet travels from one network to another. A router reads the **destination IP address**, looks in its **routing table** and sends the packet out of the matching interface. If nothing matches, the packet is dropped.

### How a router learns networks

| Source | Code in `show ip route` | Administrative distance |
|---|---|---|
| Directly connected | C | 0 |
| Static (typed by you) | S | 1 |
| EIGRP | D | 90 |
| OSPF | O | 110 |
| RIP | R | 120 |

**Administrative distance** is how trustworthy a source is. When two sources know the same network, the lower number wins.

### The static route command

`ip route 192.168.2.0 255.255.255.0 10.0.0.2`

- `192.168.2.0` is the network you want to reach.
- `255.255.255.0` is its subnet mask.
- `10.0.0.2` is the next hop, the neighbour router that takes the packet onward.

### Longest prefix match

If several routes match, the most specific one is used. A /24 route beats a /8 route. A **default route**, `ip route 0.0.0.0 0.0.0.0 <next-hop>`, matches everything and is used only when nothing else does.

### Life of a packet

1. A PC sees that the destination is outside its own subnet, so it sends the frame to its default gateway.
2. It uses **ARP** to learn the gateway's MAC address.
3. The router removes the frame, checks the destination IP and chooses a route.
4. It builds a new frame for the next link. MAC addresses change at every hop; IP addresses stay the same.
5. The reply needs its own route back.

### When to use static routes

They suit small networks and single exit points. They use no bandwidth and are predictable, but they do not adapt when a link fails.

### How it flows

```mermaid
flowchart LR
A[PC on Swat LAN] --> B[Swat<br/>route to 192.168.3.0] --> C[Dir] --> D[Peshawar] --> E[PC on Peshawar LAN]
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

Build it from an empty workspace, or open the finished [static-routing.pkt](static-routing.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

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

ip route 192.168.1.0 255.255.255.0 20.0.0.1
ip route 192.168.2.0 255.255.255.0 20.0.0.1
ip route 10.0.0.0 255.0.0.0 20.0.0.1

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

ip route 192.168.2.0 255.255.255.0 10.0.0.2
ip route 192.168.3.0 255.255.255.0 10.0.0.2
ip route 20.0.0.0 255.0.0.0 10.0.0.2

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

ip route 192.168.1.0 255.255.255.0 10.0.0.1
ip route 192.168.3.0 255.255.255.0 20.0.0.2

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC0**, run `ping 192.168.2.2`

Expected: Replies

**Test 2.** On **PC0**, run `ping 192.168.3.2`

Expected: Replies

**Test 3.** On **Swat**, run `show ip route static`

Expected: `S` routes

## Troubleshooting

- `show ip interface brief`: both status and protocol must be **up**.
- `show ip route`: check for the missing network.
- `tracert` from a PC: the last answering hop shows where the path breaks.

**Common mistakes**

- Forgetting `no shutdown` on a router interface.
- Using your own address as the next hop.
- Missing the clock rate on the DCE end of a serial cable.

## Review questions

<details><summary>What happens if only one router has a route?</summary>

Packets may arrive, but replies cannot return.

</details>

<details><summary>What is a floating static route?</summary>

A backup route given a higher distance, used only if the main route disappears.

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-02-rip-v2/README.md)
