# Lab 4: Multi-Area OSPF

> **Objective:** Use OSPF areas 0, 10 and 20 with R-2 as the Area Border Router.

**Skills:** OSPF areas, ABR, Inter-area (O IA) routes

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Multi-Area OSPF topology](images/topology.png)

R-2 has interfaces in areas 0, 10 and 20, so it is the ABR. R-1 is in area 10 and R-3 in area 20. Each sees the other's LAN as `O IA`.

## Theory

### Why areas

In one large area every router stores every link and reruns SPF after every change. Areas limit how far that detail travels, saving memory and CPU and keeping instability local.

### Rules

- **Area 0** is the backbone.
- Other areas connect to it.
- Traffic between areas passes through the backbone.

### Router roles

| Role | Meaning |
|---|---|
| Internal router | All interfaces in one area |
| Backbone router | Has an interface in area 0 |
| ABR | Connects two or more areas |
| ASBR | Brings in routes from outside OSPF |

### LSA types

| Type | Name | Describes |
|---|---|---|
| 1 | Router | A router's links, within an area |
| 2 | Network | A multi-access segment, made by the DR |
| 3 | Summary | Networks from another area, made by an ABR |
| 4 | ASBR summary | How to reach an ASBR |
| 5 | External | Routes from outside OSPF |

### Route codes

`O` is intra-area, `O IA` inter-area, `O E1`/`O E2` external.

### Special areas

A **stub** area blocks external LSAs and uses a default route. A **totally stubby** area also blocks type 3. An **NSSA** allows limited external routes.

### How it flows

```mermaid
flowchart LR
A[Area 10<br/>R-1] --- B((R-2 ABR<br/>Area 0)) --- C[Area 20<br/>R-3]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R-1 | Fa0/0 | 192.168.1.100 | 255.255.255.0 |  |
| R-1 | S0/0 | 10.0.0.1 | 255.0.0.0 |  |
| R-2 | Fa0/0 | 192.168.2.100 | 255.255.255.0 |  |
| R-2 | S0/0 | 10.0.0.2 | 255.0.0.0 |  |
| R-2 | S0/1 | 11.0.0.1 | 255.0.0.0 |  |
| R-3 | Fa0/0 | 192.168.3.100 | 255.255.255.0 |  |
| R-3 | S0/0 | 11.0.0.2 | 255.0.0.0 |  |
| PC0 | NIC | 192.168.1.1 | 255.255.255.0 | 192.168.1.100 |
| PC1 | NIC | 192.168.1.2 | 255.255.255.0 | 192.168.1.100 |
| PC2 | NIC | 192.168.1.3 | 255.255.255.0 | 192.168.1.100 |
| PC3 | NIC | 192.168.1.4 | 255.255.255.0 | 192.168.1.100 |
| PC4 | NIC | 192.168.2.2 | 255.255.255.0 | 192.168.2.100 |
| PC11 | NIC | 192.168.2.1 | 255.255.255.0 | 192.168.2.100 |
| PC12 | NIC | 192.168.3.1 | 255.255.255.0 | 192.168.3.100 |
| PC13 | NIC | 192.168.3.2 | 255.255.255.0 | 192.168.3.100 |

## Configuration steps

Build it from an empty workspace, or open the finished [ospf-multi-area.pkt](ospf-multi-area.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| R-1 S0/0 | R-2 S0/0 |
| R-2 S0/1 | R-3 S0/0 |
| R-1 Fa0/0 | Switch0 Fa0/1 |
| R-3 Fa0/0 | Switch2 Fa0/1 |
| Switch0 Fa0/2 | PC0 Fa0 |
| Switch0 Fa0/3 | PC1 Fa0 |
| Switch0 Fa0/4 | PC2 Fa0 |
| Switch0 Fa0/5 | PC3 Fa0 |
| Switch1 Fa0/2 | PC11 Fa0 |
| Switch1 Fa0/3 | PC4 Fa0 |
| Switch2 Fa0/2 | PC12 Fa0 |
| Switch2 Fa0/3 | PC13 Fa0 |
| R-2 Fa0/0 | Switch1 Fa0/1 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.1.1  Mask 255.255.255.0  Gateway 192.168.1.100
- PC1: IP 192.168.1.2  Mask 255.255.255.0  Gateway 192.168.1.100
- PC2: IP 192.168.1.3  Mask 255.255.255.0  Gateway 192.168.1.100
- PC3: IP 192.168.1.4  Mask 255.255.255.0  Gateway 192.168.1.100
- PC4: IP 192.168.2.2  Mask 255.255.255.0  Gateway 192.168.2.100
- PC11: IP 192.168.2.1  Mask 255.255.255.0  Gateway 192.168.2.100
- PC12: IP 192.168.3.1  Mask 255.255.255.0  Gateway 192.168.3.100
- PC13: IP 192.168.3.2  Mask 255.255.255.0  Gateway 192.168.3.100

**Step 3.** Configure **R-1**.

```text
enable
configure terminal
hostname R-1

interface FastEthernet0/0
 ip address 192.168.1.100 255.255.255.0
 no shutdown
exit

interface Serial0/0
 ip address 10.0.0.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router ospf 1
 network 192.168.1.0 0.0.0.255 area 10
 network 10.0.0.0 0.255.255.255 area 10
exit

end
write memory
```

**Step 4.** Configure **R-2**.

```text
enable
configure terminal
hostname R-2

interface FastEthernet0/0
 ip address 192.168.2.100 255.255.255.0
 no shutdown
exit

interface Serial0/0
 ip address 10.0.0.2 255.0.0.0
 no shutdown
exit

interface Serial0/1
 ip address 11.0.0.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router ospf 1
 network 192.168.2.0 0.0.0.255 area 0
 network 11.0.0.0 0.255.255.255 area 20
 network 10.0.0.0 0.255.255.255 area 10
exit

end
write memory
```

**Step 5.** Configure **R-3**.

```text
enable
configure terminal
hostname R-3

interface FastEthernet0/0
 ip address 192.168.3.100 255.255.255.0
 no shutdown
exit

interface Serial0/0
 ip address 11.0.0.2 255.0.0.0
 no shutdown
exit

router ospf 1
 network 192.168.3.0 0.0.0.255 area 20
 network 11.0.0.0 0.255.255.255 area 20
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC0**, run `ping 192.168.3.1`

Expected: Replies

**Test 2.** On **R-1**, run `show ip route ospf`

Expected: `O IA` routes to the other areas

## Troubleshooting

Both ends of a link must use the same area. Use `show ip ospf interface brief` and `show ip ospf`.

**Common mistakes**

- Putting the two ends of one link in different areas.

## Review questions

<details><summary>Where is summarisation configured?</summary>

On ABRs (and ASBRs for external routes).

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-05-ospf-virtual-link/README.md)
