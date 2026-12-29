# Lab 6: OSPFv3 Multi-Area (IPv6)

> **Objective:** Route IPv6 across OSPFv3 areas 0, 1 and 2.

**Skills:** OSPFv3, IPv6 addressing, Router ID, Area Border Routers

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![OSPFv3 Multi-Area (IPv6) topology](images/topology.png)

R-1 is inside area 0. R-2 joins areas 0 and 1, and R-4 joins areas 0 and 2, so both are ABRs. R-3 and R-5 are internal to areas 1 and 2.

## Theory

### Why IPv6

IPv4 has about 4.3 billion addresses, which is not enough. IPv6 uses **128 bits**.

### Writing addresses

Eight groups of hexadecimal: `2001:0db8:0012:0000:0000:0000:0000:0001`. Leading zeros may be dropped, and one run of all-zero groups becomes `::`, giving `2001:db8:12::1`.

### Address types

| Type | Starts with | Use |
|---|---|---|
| Global unicast | 2000::/3 | Internet-routable |
| Link-local | FE80::/10 | One link only; on every IPv6 interface |
| Unique local | FC00::/7 | Private use |
| Multicast | FF00::/8 | One to many |

IPv6 has no broadcast. **Neighbor Discovery** replaces ARP. `2001:db8::/32` is reserved for documentation and labs.

### OSPFv3 compared with OSPFv2

| | OSPFv2 | OSPFv3 |
|---|---|---|
| Carries | IPv4 | IPv6 |
| Enabled with | `network` | `ipv6 ospf 10 area 0` on the interface |
| Neighbours use | Interface address | Link-local address |
| Multicast | 224.0.0.5 / .6 | FF02::5 / ::6 |

Areas, cost, SPF and neighbour states work the same way.

### Router ID

It is still 32 bits, written like IPv4. With no IPv4 address on the router you must set it.

### How it flows

```mermaid
flowchart LR
A[Area 1<br/>R-3] --- B[R-2 ABR] --- C[Area 0<br/>R-1] --- D[R-4 ABR] --- E[Area 2<br/>R-5]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R-1 | Fa0/0 | 2001:DB8:12::1 | /64 |  |
| R-1 | Fa0/1 | 2001:DB8:14::1 | /64 |  |
| R-2 | Fa0/0 | 2001:DB8:12::2 | /64 |  |
| R-2 | Fa0/1 | 2001:DB8:23::2 | /64 |  |
| R-4 | Fa0/0 | 2001:DB8:45::4 | /64 |  |
| R-4 | Fa0/1 | 2001:DB8:14::4 | /64 |  |
| R-5 | Fa0/0 | 2001:DB8:45::5 | /64 |  |
| R-3 | Fa0/1 | 2001:DB8:23::3 | /64 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [ospfv3-ipv6.pkt](ospfv3-ipv6.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| R-2 Fa0/0 | R-1 Fa0/0 |
| R-1 Fa0/1 | R-4 Fa0/1 |
| R-5 Fa0/0 | R-4 Fa0/0 |
| R-2 Fa0/1 | R-3 Fa0/1 |

**Step 2.** Configure **R-1**.

```text
enable
configure terminal
hostname R-1

ipv6 unicast-routing

ipv6 router ospf 10
 router-id 1.1.1.1
exit

interface FastEthernet0/0
 ipv6 address 2001:DB8:12::1/64
 ipv6 ospf 10 area 0
 no shutdown
exit

interface FastEthernet0/1
 ipv6 address 2001:DB8:14::1/64
 ipv6 ospf 10 area 0
 no shutdown
exit

end
write memory
```

**Step 3.** Configure **R-2**.

```text
enable
configure terminal
hostname R-2

ipv6 unicast-routing

ipv6 router ospf 10
 router-id 2.2.2.2
exit

interface FastEthernet0/0
 ipv6 address 2001:DB8:12::2/64
 ipv6 ospf 10 area 0
 no shutdown
exit

interface FastEthernet0/1
 ipv6 address 2001:DB8:23::2/64
 ipv6 ospf 10 area 1
 no shutdown
exit

end
write memory
```

**Step 4.** Configure **R-4**.

```text
enable
configure terminal
hostname R-4

ipv6 unicast-routing

ipv6 router ospf 10
 router-id 4.4.4.4
exit

interface FastEthernet0/0
 ipv6 address 2001:DB8:45::4/64
 ipv6 ospf 10 area 2
 no shutdown
exit

interface FastEthernet0/1
 ipv6 address 2001:DB8:14::4/64
 ipv6 ospf 10 area 0
 no shutdown
exit

end
write memory
```

**Step 5.** Configure **R-5**.

```text
enable
configure terminal
hostname R-5

ipv6 unicast-routing

ipv6 router ospf 10
 router-id 5.5.5.5
exit

interface FastEthernet0/0
 ipv6 address 2001:DB8:45::5/64
 ipv6 ospf 10 area 2
 no shutdown
exit

end
write memory
```

**Step 6.** Configure **R-3**.

```text
enable
configure terminal
hostname R-3

ipv6 unicast-routing

ipv6 router ospf 10
 router-id 3.3.3.3
exit

interface FastEthernet0/1
 ipv6 address 2001:DB8:23::3/64
 ipv6 ospf 10 area 1
 no shutdown
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **R-3**, run `show ipv6 route ospf`

Expected: `OI` routes to the other areas

**Test 2.** On **R-3**, run `ping 2001:db8:45::5`

Expected: Replies

**Test 3.** On **R-1**, run `show ipv6 ospf neighbor`

Expected: R-2 and R-4 in FULL state

## Troubleshooting

`show ipv6 interface brief`, `show ipv6 ospf neighbor`, `show ipv6 route ospf`.

**Common mistakes**

- Forgetting `ipv6 unicast-routing`.
- Forgetting the router-id on a router with no IPv4 address.

## Review questions

<details><summary>What is required before routing IPv6?</summary>

`ipv6 unicast-routing`.

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-07-eigrp/README.md)
