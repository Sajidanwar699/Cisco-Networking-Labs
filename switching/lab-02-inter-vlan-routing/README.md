# Lab 2: Inter-VLAN Routing: Router on a Stick

> **Objective:** Route between VLANs 1, 2 (Accounts) and 3 (HR) using subinterfaces on one router port.

**Skills:** Subinterfaces, encapsulation dot1Q, Native VLAN

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Inter-VLAN Routing: Router on a Stick topology](images/topology.png)

| VLAN | Name | Gateway |
|---|---|---|
| 1 | default (native) | 192.168.1.1 |
| 2 | Accounts | 192.168.2.1 |
| 3 | HR | 192.168.3.1 |

## Theory

### Why it is needed

Each VLAN is its own network. Moving traffic between VLANs is routing, which works at **Layer 3**. Each VLAN therefore needs its own subnet and gateway.

### Three ways to do it

| Method | How | Notes |
|---|---|---|
| One router port per VLAN | A cable for each VLAN | Runs out of ports quickly |
| Router on a stick | One trunk and subinterfaces | Cheap; the single link can become a bottleneck |
| Layer 3 switch | Virtual interfaces (SVIs) | Fast; usual in larger networks |

### Subinterfaces

A physical port is split into logical ports such as `Fa0/0.2`. Each has:
- `encapsulation dot1Q 2`, which says it handles frames tagged VLAN 2;
- an IP address, which is the gateway for that VLAN.

The physical port needs no address but must be `no shutdown`.

### Step by step: PC0 pings a PC in VLAN 2

1. PC0 sees a different subnet and sends the frame to 192.168.1.1.
2. The switch passes it up the trunk to the router.
3. The router receives it on the VLAN 1 subinterface and routes to 192.168.2.0.
4. It sends it back down the same cable tagged VLAN 2.
5. The switch removes the tag and delivers it.

### How it flows

```mermaid
sequenceDiagram
participant A as PC in VLAN 1
participant S as Switch
participant R as Router
participant B as PC in VLAN 2
A->>S: Frame to gateway 192.168.1.1
S->>R: Trunk
R->>S: Routed, tagged VLAN 2
S->>B: Delivered untagged
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | NIC | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 |
| PC2 | NIC | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC3 | NIC | 192.168.2.3 | 255.255.255.0 | 192.168.2.1 |
| PC4 | NIC | 192.168.2.4 | 255.255.255.0 | 192.168.2.1 |
| Router1 | Fa0/0.1 | 192.168.1.1 | 255.255.255.0 |  |
| Router1 | Fa0/0.2 | 192.168.2.1 | 255.255.255.0 |  |
| Router1 | Fa0/0.3 | 192.168.3.1 | 255.255.255.0 |  |
| PC5 | NIC | 192.168.3.2 | 255.255.255.0 | 192.168.3.1 |
| PC6 | NIC | 192.168.3.3 | 255.255.255.0 | 192.168.3.1 |

## Configuration steps

Build it from an empty workspace, or open the finished [inter-vlan-routing.pkt](inter-vlan-routing.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Router1 Fa0/0 | SW-1 Fa0/1 |
| SW-1 Fa0/2 | PC0 Fa0 |
| SW-1 Fa0/3 | PC1 Fa0 |
| SW-1 Fa0/4 | PC2 Fa0 |
| SW-1 Fa0/5 | PC3 Fa0 |
| SW-1 Fa0/6 | PC4 Fa0 |
| SW-1 Fa0/7 | PC5 Fa0 |
| SW-1 Fa0/8 | PC6 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.1.2  Mask 255.255.255.0  Gateway 192.168.1.1
- PC1: IP 192.168.1.3  Mask 255.255.255.0  Gateway 192.168.1.1
- PC2: IP 192.168.2.2  Mask 255.255.255.0  Gateway 192.168.2.1
- PC3: IP 192.168.2.3  Mask 255.255.255.0  Gateway 192.168.2.1
- PC4: IP 192.168.2.4  Mask 255.255.255.0  Gateway 192.168.2.1
- PC5: IP 192.168.3.2  Mask 255.255.255.0  Gateway 192.168.3.1
- PC6: IP 192.168.3.3  Mask 255.255.255.0  Gateway 192.168.3.1

**Step 3.** Configure **SW-1**.

```text
enable
configure terminal
hostname SW-1

! Create the VLANs
vlan 2
 name Accounts
exit
vlan 3
 name HR
exit

interface FastEthernet0/1
 switchport trunk allowed vlan 1-3
 switchport mode trunk
exit

interface FastEthernet0/2
 switchport mode access
exit

interface FastEthernet0/3
 switchport mode access
exit

interface FastEthernet0/4
 switchport access vlan 2
 switchport mode access
exit

interface FastEthernet0/5
 switchport access vlan 2
 switchport mode access
exit

interface FastEthernet0/6
 switchport access vlan 2
 switchport mode access
exit

interface FastEthernet0/7
 switchport access vlan 3
 switchport mode access
exit

interface FastEthernet0/8
 switchport access vlan 3
 switchport mode access
exit

end
write memory
```

**Step 4.** Configure **Router1**.

```text
enable
configure terminal

interface FastEthernet0/0
 no shutdown
exit

interface FastEthernet0/0.1
 encapsulation dot1Q 1 native
 ip address 192.168.1.1 255.255.255.0
exit

interface FastEthernet0/0.2
 encapsulation dot1Q 2
 ip address 192.168.2.1 255.255.255.0
exit

interface FastEthernet0/0.3
 encapsulation dot1Q 3
 ip address 192.168.3.1 255.255.255.0
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC0**, run `ping 192.168.2.2`

Expected: Replies (VLAN 1 to 2)

**Test 2.** On **PC0**, run `ping 192.168.3.2`

Expected: Replies (VLAN 1 to 3)

**Test 3.** On **Router**, run `show ip interface brief`

Expected: Subinterfaces up/up

## Troubleshooting

- The switch port to the router must be a trunk.
- The subinterface VLAN number must match the switch VLAN.
- Each PC gateway must be its own subinterface address.
- Check with `show ip interface brief`, `show ip route` and `show interfaces trunk`.

**Common mistakes**

- Forgetting `no shutdown` on the physical port Fa0/0.
- Wrong default gateway on a PC.

## Review questions

<details><summary>Must the subinterface number equal the VLAN ID?</summary>

No, but matching them avoids confusion.

</details>

<details><summary>What does `native` mean in the encapsulation line?</summary>

Frames for that VLAN travel untagged.

</details>

---
[Switching labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-03-vtp/README.md)
