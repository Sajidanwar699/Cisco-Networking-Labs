# Lab 5: OSPF Virtual Link

> **Objective:** Join R-1's Area 1 to the backbone with a virtual link from R-1 to R-3 across transit Area 2.

**Skills:** Virtual link, Transit area, Router ID, Loopback interfaces

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![OSPF Virtual Link topology](images/topology.png)

R-1 (10.10.10.10) and R-3 (30.30.30.30) form the virtual link through area 2. Then R-4 in area 0 learns the area 1 loopbacks as `O IA`.

## Theory

### The rule being worked around

Every area must connect to area 0. Sometimes, after a merger or a design mistake, one cannot. In this lab area 1 sits behind R-1, which has no physical link to area 0.

### What a virtual link is

A logical tunnel-like adjacency in area 0 between two ABRs, carried across a **transit area**. One end must already touch area 0.

### Conditions

- The transit area cannot be a stub area.
- Both ends use the other's **Router ID**.
- Both ends must be configured.

### Commands

On R-1: `area 2 virtual-link 30.30.30.30`

On R-3: `area 2 virtual-link 10.10.10.10`

The area in the command is the transit area, not the disconnected one.

### Loopback interfaces

A loopback is a software interface that stays up while the router runs. It gives a stable Router ID and can imitate extra networks, such as 11.0.0.0 to 11.0.3.0 here. OSPF advertises a loopback as a /32 host route by default.

### How it flows

```mermaid
flowchart LR
A[Area 1<br/>loopbacks] --- R1[R-1] ---|Area 2 transit| R3[R-3] --- Z[Area 0<br/>R-4]
R1 -. virtual link .- R3
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R-1 | Loopback0 | 10.10.10.10 | 255.255.255.255 |  |
| R-1 | Loopback1 | 11.0.0.1 | 255.255.255.0 |  |
| R-1 | Loopback2 | 11.0.1.1 | 255.255.255.0 |  |
| R-1 | Loopback3 | 11.0.2.1 | 255.255.255.0 |  |
| R-1 | Loopback4 | 11.0.3.1 | 255.255.255.0 |  |
| R-1 | S0/0 | 1.1.1.1 | 255.0.0.0 |  |
| R-2 | Loopback0 | 20.20.20.20 | 255.255.255.255 |  |
| R-2 | S0/0 | 1.1.1.2 | 255.0.0.0 |  |
| R-2 | S0/1 | 2.2.2.1 | 255.0.0.0 |  |
| R-3 | Loopback0 | 30.30.30.30 | 255.255.255.255 |  |
| R-3 | S0/0 | 3.3.3.1 | 255.0.0.0 |  |
| R-3 | S0/1 | 2.2.2.2 | 255.0.0.0 |  |
| R-4 | Loopback0 | 40.40.40.40 | 255.255.255.255 |  |
| R-4 | S0/0 | 3.3.3.2 | 255.0.0.0 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [ospf-virtual-link.pkt](ospf-virtual-link.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| R-2 S0/1 | R-3 S0/1 |
| R-3 S0/0 | R-4 S0/0 |
| R-1 S0/0 | R-2 S0/0 |

**Step 2.** Configure **R-1**.

```text
enable
configure terminal
hostname R-1

interface Loopback0
 ip address 10.10.10.10 255.255.255.255
exit

interface Loopback1
 ip address 11.0.0.1 255.255.255.0
exit

interface Loopback2
 ip address 11.0.1.1 255.255.255.0
exit

interface Loopback3
 ip address 11.0.2.1 255.255.255.0
exit

interface Loopback4
 ip address 11.0.3.1 255.255.255.0
exit

interface Serial0/0
 ip address 1.1.1.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router ospf 10
 router-id 10.10.10.10
 area 2 virtual-link 30.30.30.30
 network 1.1.1.1 0.0.0.0 area 2
 network 10.10.10.10 0.0.0.0 area 2
 network 11.0.0.0 0.255.255.255 area 1
exit

end
write memory
```

**Step 3.** Configure **R-2**.

```text
enable
configure terminal
hostname R-2

interface Loopback0
 ip address 20.20.20.20 255.255.255.255
exit

interface Serial0/0
 ip address 1.1.1.2 255.0.0.0
 no shutdown
exit

interface Serial0/1
 ip address 2.2.2.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

router ospf 10
 router-id 20.20.20.20
 network 0.0.0.0 255.255.255.255 area 2
exit

end
write memory
```

**Step 4.** Configure **R-3**.

```text
enable
configure terminal
hostname R-3

interface Loopback0
 ip address 30.30.30.30 255.255.255.255
exit

interface Serial0/0
 ip address 3.3.3.1 255.0.0.0
 clock rate 64000
 no shutdown
exit

interface Serial0/1
 ip address 2.2.2.2 255.0.0.0
 no shutdown
exit

router ospf 10
 router-id 30.30.30.30
 area 2 virtual-link 10.10.10.10
 network 2.2.2.2 0.0.0.0 area 2
 network 30.30.30.30 0.0.0.0 area 2
 network 3.3.3.1 0.0.0.0 area 0
exit

end
write memory
```

**Step 5.** Configure **R-4**.

```text
enable
configure terminal
hostname R-4

interface Loopback0
 ip address 40.40.40.40 255.255.255.255
exit

interface Serial0/0
 ip address 3.3.3.2 255.0.0.0
 no shutdown
exit

router ospf 10
 router-id 40.40.40.40
 network 0.0.0.0 255.255.255.255 area 0
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **R-1**, run `show ip ospf virtual-links`

Expected: Link to 30.30.30.30 is up

**Test 2.** On **R-4**, run `show ip route ospf`

Expected: `O IA` routes to the 11.0.x.x loopbacks

**Test 3.** On **R-4**, run `ping 11.0.3.1`

Expected: Replies

## Troubleshooting

`show ip ospf virtual-links` should show the link up. If not, check Router IDs with `show ip ospf`.

**Common mistakes**

- Using an interface IP in `area 2 virtual-link`.
- Configuring only one end.

## Review questions

<details><summary>Is it a good permanent design?</summary>

No. It is a temporary repair; a physical connection to area 0 is better.

</details>

---
[Routing labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-06-ospfv3-ipv6/README.md)
