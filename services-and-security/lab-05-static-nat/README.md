# Lab 5: Static NAT

> **Objective:** Translate inside host 10.0.0.1 to the public address 212.100.100.10.

**Skills:** Inside local / inside global, ip nat inside / outside

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Static NAT topology](images/topology.png)

Router0 and Router2 act as hosts, and Router1 performs the translation.

## Theory

### Why NAT

Private addresses cannot travel on the Internet. NAT rewrites them to public addresses at the network edge, saving public addresses.

### Private ranges

10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16.

### Four names

| Term | Meaning | In this lab |
|---|---|---|
| Inside local | Private address of the inside host | 10.0.0.1 |
| Inside global | Public address representing it | 212.100.100.10 |
| Outside global | Real address of the outside host | 212.100.100.1 |
| Outside local | How the inside sees that host | 212.100.100.1 |

### Types

| Type | Mapping | Use |
|---|---|---|
| Static | One to one, permanent | Servers reachable from outside |
| Dynamic | From a pool | Several hosts |
| PAT (overload) | Many to one, told apart by port | Home and office Internet |

### How a packet is translated

1. 10.0.0.1 sends to 212.100.100.1.
2. Router1 receives it on the **inside** interface, routes it, and changes the source to 212.100.100.10.
3. The reply arrives on the **outside** interface for 212.100.100.10.
4. Router1 changes the destination back to 10.0.0.1.

### Commands

`ip nat inside`, `ip nat outside`, `ip nat inside source static 10.0.0.1 212.100.100.10`, `show ip nat translations`, `show ip nat statistics`.

### How it flows

```mermaid
sequenceDiagram
participant H as Router0 10.0.0.1
participant N as Router1 NAT
participant O as Router2 212.100.100.1
H->>N: Source 10.0.0.1
N->>O: Source 212.100.100.10
O->>N: To 212.100.100.10
N->>H: To 10.0.0.1
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Router0 | Fa0/0 | 10.0.0.1 | 255.255.255.0 |  |
| Router1 | Fa0/0 | 10.0.0.2 | 255.255.255.0 |  |
| Router1 | Fa0/1 | 212.100.100.2 | 255.255.255.0 |  |
| Router2 | Fa0/0 | 212.100.100.1 | 255.255.255.0 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [static-nat.pkt](static-nat.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Router1 Fa0/1 | Router2 Fa0/0 |
| Router0 Fa0/0 | Router1 Fa0/0 |

**Step 2.** Configure **Router0**.

```text
enable
configure terminal

no ip routing

interface FastEthernet0/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
exit

ip default-gateway 10.0.0.2

end
write memory
```

**Step 3.** Configure **Router1**.

```text
enable
configure terminal

interface FastEthernet0/0
 ip address 10.0.0.2 255.255.255.0
 ip nat inside
 no shutdown
exit

interface FastEthernet0/1
 ip address 212.100.100.2 255.255.255.0
 ip nat outside
 no shutdown
exit

ip nat inside source static 10.0.0.1 212.100.100.10

end
write memory
```

**Step 4.** Configure **Router2**.

```text
enable
configure terminal

no ip routing

interface FastEthernet0/0
 ip address 212.100.100.1 255.255.255.0
 no shutdown
exit

ip default-gateway 212.100.100.2

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **Router0**, run `ping 212.100.100.1`

Expected: Replies

**Test 2.** On **Router1**, run `show ip nat translations`

Expected: 10.0.0.1 mapped to 212.100.100.10

**Test 3.** On **Router2**, run `ping 212.100.100.10`

Expected: Replies

## Troubleshooting

Check that inside and outside are not swapped. NAT is not a firewall; use ACLs for filtering.

**Common mistakes**

- Swapping inside and outside.

> Topology based on a lab from [www.ipcisco.com](https://www.ipcisco.com).

---
[Services and Security labs](../README.md) · [All labs](../../README.md)
