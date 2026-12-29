# Lab 1: VLANs and Trunking across Two Switches

> **Objective:** Separate hosts into VLANs 1, 2 (R&D) and 3 (HR) and carry them over a trunk.

**Skills:** Access ports, 802.1Q trunk, VLAN isolation

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![VLANs and Trunking across Two Switches topology](images/topology.png)

Two switches share VLANs 1, 2 and 3 across a trunk. All PCs use 10.0.0.0/24, which proves that VLANs separate them even when their IP addresses look compatible. PC0 reaches PC4 (both VLAN 2) but not PC1 (VLAN 1).

## Theory

### The problem

A switch normally puts every port in one **broadcast domain**: a broadcast from one PC reaches all of them. Large flat networks waste bandwidth and give no separation between departments.

### What a VLAN does

A **Virtual LAN** divides one switch into several logical switches. Benefits are smaller broadcast domains, better security and grouping by role rather than by cable position.

### VLAN numbers

| Range | Use |
|---|---|
| 1 | Default VLAN; all ports start here and it cannot be deleted |
| 2-1001 | Normal range |
| 1002-1005 | Reserved for old technologies |
| 1006-4094 | Extended range |

### Access and trunk ports

- An **access port** belongs to one VLAN. The end device knows nothing about VLANs.
- A **trunk port** carries many VLANs between switches, or to a router.

### 802.1Q tagging

On a trunk the switch inserts a 4-byte tag into each frame. It holds a 12-bit **VLAN ID**, so the other switch knows where the frame belongs. The tag is removed before delivery to the PC.
The **native VLAN** (1 by default) is sent without a tag. It must match on both ends.

### Commands explained

| Command | Meaning |
|---|---|
| `vlan 2` | Create VLAN 2 |
| `name R&D` | Give it a readable name |
| `switchport mode access` | Make the port an access port |
| `switchport access vlan 2` | Put the port in VLAN 2 |
| `switchport mode trunk` | Make the port a trunk |
| `switchport trunk allowed vlan 1-3` | Limit which VLANs cross it |

### How it flows

```mermaid
flowchart LR
A[PC0<br/>VLAN 2] -->|untagged| B[SW-1] -->|trunk: tag 2| C[SW-2] -->|untagged| D[PC4<br/>VLAN 2]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | NIC | 10.0.0.1 | 255.255.255.0 |  |
| PC1 | NIC | 10.0.0.2 | 255.255.255.0 |  |
| PC2 | NIC | 10.0.0.3 | 255.255.255.0 |  |
| PC3 | NIC | 10.0.0.4 | 255.255.255.0 |  |
| PC4 | NIC | 10.0.0.5 | 255.255.255.0 |  |
| PC5 | NIC | 10.0.0.6 | 255.255.255.0 |  |
| PC6 | NIC | 10.0.0.7 | 255.255.255.0 |  |
| PC7 | NIC | 10.0.0.8 | 255.255.255.0 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [vlans-trunking.pkt](vlans-trunking.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Switch0 Fa0/1 | Switch1 Fa0/1 |
| Switch0 Fa0/2 | PC0 Fa0 |
| Switch0 Fa0/3 | PC1 Fa0 |
| Switch0 Fa0/4 | PC2 Fa0 |
| Switch0 Fa0/5 | PC3 Fa0 |
| Switch1 Fa0/2 | PC4 Fa0 |
| Switch1 Fa0/3 | PC5 Fa0 |
| Switch1 Fa0/4 | PC6 Fa0 |
| Switch1 Fa0/5 | PC7 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 10.0.0.1  Mask 255.255.255.0
- PC1: IP 10.0.0.2  Mask 255.255.255.0
- PC2: IP 10.0.0.3  Mask 255.255.255.0
- PC3: IP 10.0.0.4  Mask 255.255.255.0
- PC4: IP 10.0.0.5  Mask 255.255.255.0
- PC5: IP 10.0.0.6  Mask 255.255.255.0
- PC6: IP 10.0.0.7  Mask 255.255.255.0
- PC7: IP 10.0.0.8  Mask 255.255.255.0

**Step 3.** Configure **Switch0**.

```text
enable
configure terminal
hostname SW-1

! Create the VLANs
vlan 2
 name R&D
exit
vlan 3
 name HR
exit

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 1-3
exit

interface FastEthernet0/2
 switchport access vlan 2
 switchport mode access
exit

interface FastEthernet0/3
 switchport mode access
exit

interface FastEthernet0/4
 switchport mode access
exit

interface FastEthernet0/5
 switchport access vlan 3
 switchport mode access
exit

end
write memory
```

**Step 4.** Configure **Switch1**.

```text
enable
configure terminal
hostname SW-2

! Create the VLANs
vlan 2
 name R&D
exit
vlan 3
 name HR
exit

interface FastEthernet0/1
 switchport trunk allowed vlan 1-3
 switchport mode trunk
exit

interface FastEthernet0/2
 switchport access vlan 2
 switchport mode access
exit

interface FastEthernet0/3
 switchport mode access
exit

interface FastEthernet0/4
 switchport mode access
exit

interface FastEthernet0/5
 switchport access vlan 3
 switchport mode access
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC0**, run `ping 10.0.0.5`

Expected: Replies (both VLAN 2)

**Test 2.** On **PC0**, run `ping 10.0.0.2`

Expected: Fails (VLAN 2 to VLAN 1)

**Test 3.** On **SW-1**, run `show vlan brief`

Expected: VLANs 2 and 3 with their ports

## Troubleshooting

- `show vlan brief`: is each port in the right VLAN?
- `show interfaces trunk`: is the link trunking and is the VLAN allowed?

**Common mistakes**

- Creating the VLAN on only one switch.
- Leaving the link between switches as an access port.

## Review questions

<details><summary>Can two VLANs communicate through a switch alone?</summary>

No, a Layer 3 device is needed.

</details>

<details><summary>Why change the native VLAN in real networks?</summary>

To reduce the risk of VLAN hopping attacks.

</details>

---
[Switching labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-02-inter-vlan-routing/README.md)
