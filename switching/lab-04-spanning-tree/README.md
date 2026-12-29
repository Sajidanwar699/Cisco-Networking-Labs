# Lab 4: Spanning Tree Protocol

> **Objective:** Watch PVST block one link in a four-switch loop.

**Skills:** Root bridge election, Port roles, Port states

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Spanning Tree Protocol topology](images/topology.png)

Four switches form a square. Switch0 has priority 24577, so it is root. One port on the far side of the square should block; confirm which with `show spanning-tree`.

## Theory

### The problem with loops

Redundant links are useful when a cable fails. But Ethernet frames have no lifetime counter, so in a loop a broadcast circles forever. This causes a **broadcast storm**, duplicate frames and an unstable MAC address table.

### The solution

STP (IEEE 802.1D) builds a loop-free tree by blocking some ports. If an active link fails, a blocked port takes over. Cisco's **PVST** runs one tree per VLAN.

### Election, step by step

1. **Root bridge:** lowest Bridge ID wins. Bridge ID = priority + MAC address. The default priority is 32768 plus the VLAN number (32769 for VLAN 1).
2. **Root port:** every other switch picks its cheapest path to the root.
3. **Designated port:** each link gets one forwarding port, on the side closer to the root.
4. **All remaining ports block.**

Ties are broken by the lowest sender Bridge ID, then the lowest sender port ID.

### Path cost

| Speed | Cost |
|---|---|
| 10 Mb/s | 100 |
| 100 Mb/s | 19 |
| 1 Gb/s | 4 |
| 10 Gb/s | 2 |

### Port states

| State | Forwards data | Learns MACs | Typical time |
|---|---|---|---|
| Blocking | No | No | up to 20 s (max age) |
| Listening | No | No | 15 s |
| Learning | No | Yes | 15 s |
| Forwarding | Yes | Yes | |

Switches exchange **BPDUs** every 2 seconds. This is why a new link stays amber for about 30 seconds.

### Related features

**PortFast** lets a PC port forward at once. **BPDU Guard** shuts such a port if a switch is connected. **Rapid STP** (802.1w) recovers much faster.

### How it flows

```mermaid
flowchart LR
A[Elect root bridge] --> B[Choose root ports] --> C[Choose designated ports] --> D[Block the rest]
```

## Addressing

No IP addressing is needed for this lab.

## Configuration steps

Build it from an empty workspace, or open the finished [spanning-tree.pkt](spanning-tree.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Switch0 Fa0/1 | Switch1 Fa0/1 |
| Switch0 Fa0/2 | Switch2 Fa0/2 |
| Switch1 Fa0/2 | Switch3 Fa0/2 |
| Switch2 Fa0/1 | Switch3 Fa0/1 |

**Step 2.** Configure **Switch0**.

```text
enable
configure terminal

spanning-tree vlan 1 priority 24577

end
write memory
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **each switch**, run `show spanning-tree`

Expected: Switch0 is root; Switch3 Fa0/2 is expected to be blocking

## Troubleshooting

**Common mistakes**

- Leaving the root election to chance.
- Assuming an orange light means a broken cable; it may be a blocked port.

## Review questions

<details><summary>Lower or higher priority wins?</summary>

Lower.

</details>

<details><summary>Why set the root yourself?</summary>

Otherwise the oldest switch, with the lowest MAC, may win.

</details>

> Topology based on a lab from [www.ipcisco.com](https://www.ipcisco.com).

---
[Switching labs](../README.md) · [All labs](../../README.md)
