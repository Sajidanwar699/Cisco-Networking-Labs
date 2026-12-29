# Lab 3: VLAN Trunking Protocol (VTP)

> **Objective:** Synchronise VLANs 10, 20 and 30 between two multilayer switches in VTP domain `cisco` (version 2).

**Skills:** VTP server and client, Trunk, Revision number

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![VLAN Trunking Protocol (VTP) topology](images/topology.png)

SwitchA is the server and SwitchB the client, in domain `cisco`. VLANs 10, 20 and 30 are created on SwitchA and appear on SwitchB. PCs in the same VLAN reach each other across the trunk.

## Theory

### Purpose

VTP is a Cisco protocol that shares the VLAN list between switches, so you create a VLAN once rather than on every switch.

### Modes

| Mode | Create or delete VLANs | Follows updates | Forwards updates |
|---|---|---|---|
| Server (default) | Yes | Yes | Yes |
| Client | No | Yes | Yes |
| Transparent | Local only | No | Yes |

### What must match

- Domain name
- Password, if set
- A working **trunk** between the switches

### Revision number

Every VLAN change raises the **configuration revision** by one. A switch accepts information with a higher number than its own. Summary advertisements are also sent every five minutes.

**Warning:** an old switch with a higher revision number can overwrite or erase the VLANs of the whole domain. Before connecting a used switch, reset its revision by setting it to transparent mode and back.

### What VTP does not do

It does not assign ports to VLANs and it does not route between VLANs.

### Commands

`vtp domain cisco`, `vtp password abc123`, `vtp mode server` or `client`, `vtp version 2`, `show vtp status`, `show vtp password`.

### How it flows

```mermaid
flowchart LR
S[SwitchA: VTP server<br/>create VLANs] -->|advertisement over trunk| C[SwitchB: VTP client<br/>learns VLANs]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | NIC | 192.168.10.1 | 255.255.255.0 |  |
| PC1 | NIC | 192.168.20.1 | 255.255.255.0 |  |
| PC2 | NIC | 192.168.10.2 | 255.255.255.0 |  |
| PC3 | NIC | 192.168.20.2 | 255.255.255.0 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [vtp.pkt](vtp.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Multilayer Switch0 Fa0/24 | Multilayer Switch1 Fa0/24 |
| PC0 Fa0 | Multilayer Switch0 Fa0/1 |
| PC1 Fa0 | Multilayer Switch0 Fa0/2 |
| PC2 Fa0 | Multilayer Switch1 Fa0/1 |
| PC3 Fa0 | Multilayer Switch1 Fa0/2 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: IP 192.168.10.1  Mask 255.255.255.0
- PC1: IP 192.168.20.1  Mask 255.255.255.0
- PC2: IP 192.168.10.2  Mask 255.255.255.0
- PC3: IP 192.168.20.2  Mask 255.255.255.0

**Step 3.** Configure **Multilayer Switch0**.

```text
enable
configure terminal
hostname SwitchA

! VTP settings
vtp domain cisco
vtp password abc123
vtp mode server
vtp version 2

! Create the VLANs
vlan 10
exit
vlan 20
exit
vlan 30
exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit

interface FastEthernet0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

end
write memory
```

**Step 4.** Configure **Multilayer Switch1**.

```text
enable
configure terminal
hostname SwitchB

! VTP settings
vtp domain cisco
vtp password abc123
vtp mode client

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit

interface FastEthernet0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **SwitchB**, run `show vtp status`

Expected: Client mode, domain cisco

**Test 2.** On **PC0**, run `ping 192.168.10.2`

Expected: Replies (VLAN 10 across the trunk)

**Test 3.** On **PC1**, run `ping 192.168.20.2`

Expected: Replies (VLAN 20 across the trunk)

**Test 4.** On **PC0**, run `ping 192.168.20.1`

Expected: Fails (different VLAN)

## Troubleshooting

If VLANs do not appear: check domain spelling (case matters), password, version and `show interfaces trunk`.

**Common mistakes**

- Adding a used switch with a higher revision number, which can erase VLANs.
- No trunk between the switches.

## Review questions

<details><summary>Why do some networks use transparent mode?</summary>

To avoid accidental network-wide VLAN changes.

</details>

<details><summary>Can you add a VLAN on a client?</summary>

No.

</details>

---
[Switching labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-04-spanning-tree/README.md)
