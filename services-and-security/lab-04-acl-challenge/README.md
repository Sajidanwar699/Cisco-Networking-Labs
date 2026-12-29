# Lab 4: Extended ACL Challenge

> **Objective:** Of the 192.168.33.0/24 hosts, let only PC C reach the Financial Web Server over HTTP.

**Skills:** Extended ACL 100, OSPF, Outbound filtering

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![Extended ACL Challenge topology](images/topology.png)

## Theory

### A method that works

1. Write the requirement in one sentence.
2. Identify source, destination, protocol and port.
3. Choose standard or extended.
4. Choose the router, interface and direction.
5. Order the rules from specific to general.
6. Test both what should pass and what should fail.

### Reading the requirement

"Only PC C may open the financial web server" means: permit C to that server on port 80, deny the rest of 192.168.33.0/24 to it on port 80, permit everything else.

### Why this placement works

The list is outbound on Router1 Fa0/1, the interface facing the servers. That is close to the destination. Inbound on the PC side (Fa0/0) would also work and would drop traffic earlier, which is the usual advice for extended ACLs.

### Limits of this filter

It blocks HTTP only. HTTPS (443) and ping are still allowed. A real policy would cover every service that matters.

### Practice extensions

- Block HTTPS as well.
- Rewrite it as a named ACL.
- Allow ping only from PC C.

### Checking

`show access-lists` should show counts rising on the line you expect.

### How it flows

```mermaid
flowchart TD
A[Write the requirement] --> B[Source, destination, port] --> C[Router, interface, direction] --> D[Specific rules first] --> E[Test permit and deny]
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Financial Web Server | NIC | 172.22.242.23 | 255.255.0.0 | 172.22.242.30 |
| DNS Server | NIC | 172.22.242.24 | 255.255.0.0 | 172.22.242.30 |
| Public Web Server | NIC | 172.22.242.25 | 255.255.0.0 | 172.22.242.30 |
| A | NIC | 192.168.33.1 | 255.255.255.0 | 192.168.33.254 |
| B | NIC | 192.168.33.2 | 255.255.255.0 | 192.168.33.254 |
| C | NIC | 192.168.33.3 | 255.255.255.0 | 192.168.33.254 |
| D | NIC | 192.168.33.4 | 255.255.255.0 | 192.168.33.254 |
| Router1 | Fa0/0 | 192.168.33.254 | 255.255.255.0 |  |
| Router1 | Fa0/1 | 172.22.242.30 | 255.255.0.0 |  |
| Router1 | S0/1 | 198.18.196.66 | 255.255.255.0 |  |
| Router2 | S0/1 | 198.18.196.65 | 255.255.255.0 |  |

## Configuration steps

Build it from an empty workspace, or open the finished [acl-challenge.pkt](acl-challenge.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Router1 Fa0/0 | Switch1 Fa0/5 |
| Switch1 Fa0/1 | A Fa0 |
| Switch1 Fa0/2 | B Fa0 |
| Switch1 Fa0/3 | C Fa0 |
| Switch1 Fa0/4 | D Fa0 |
| Switch0 Fa0/2 | Financial Web Server Fa0 |
| DNS Server Fa0 | Switch0 Fa0/3 |
| Public Web Server Fa0 | Switch0 Fa0/4 |
| Router2 S0/1 | Router1 S0/1 |
| Switch0 Fa0/1 | Router1 Fa0/1 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- Financial Web Server: IP 172.22.242.23  Mask 255.255.0.0  Gateway 172.22.242.30
- DNS Server: IP 172.22.242.24  Mask 255.255.0.0  Gateway 172.22.242.30
- Public Web Server: IP 172.22.242.25  Mask 255.255.0.0  Gateway 172.22.242.30
- A: IP 192.168.33.1  Mask 255.255.255.0  Gateway 192.168.33.254  DNS 172.22.242.24
- B: IP 192.168.33.2  Mask 255.255.255.0  Gateway 192.168.33.254  DNS 172.22.242.24
- C: IP 192.168.33.3  Mask 255.255.255.0  Gateway 192.168.33.254  DNS 172.22.242.24
- D: IP 192.168.33.4  Mask 255.255.255.0  Gateway 192.168.33.254  DNS 172.22.242.24

**Try it yourself first**, then open the solution.

<details><summary><b>Show the solution</b></summary>

**Step 3.** Configure **Router1**.

```text
enable
configure terminal
access-list 100 permit tcp host 192.168.33.3 host 172.22.242.23 eq www
access-list 100 deny tcp 192.168.33.0 0.0.0.255 host 172.22.242.23 eq www
access-list 100 permit ip any any

interface FastEthernet0/0
 ip address 192.168.33.254 255.255.255.0
 no shutdown
exit

interface FastEthernet0/1
 ip address 172.22.242.30 255.255.0.0
 ip access-group 100 out
 no shutdown
exit

interface Serial0/1
 ip address 198.18.196.66 255.255.255.0
 no shutdown
exit

router ospf 10
 network 192.168.33.0 0.0.0.255 area 0
 network 172.22.0.0 0.0.255.255 area 0
 network 198.18.196.0 0.0.0.255 area 0
exit

end
write memory
```

**Step 4.** Configure **Router2**.

```text
enable
configure terminal

interface Serial0/1
 ip address 198.18.196.65 255.255.255.0
 clock rate 64000
 no shutdown
exit

router ospf 10
 network 198.18.196.0 0.0.0.255 area 0
exit

end
write memory
```

</details>

**Step 5.** Set up the server services.

```text
 Web servers > Services > HTTP: On
 DNS server > Services > DNS: On
 A record finance.lab -> 172.22.242.23
 A record public.lab -> 172.22.242.25
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **C**, run `browse http://finance.lab`

Expected: Loads

**Test 2.** On **A**, run `browse http://finance.lab`

Expected: Blocked

**Test 3.** On **A**, run `browse http://public.lab`

Expected: Loads

**Test 4.** On **Router1**, run `show access-lists`

Expected: Match counters increase

## Troubleshooting

**Common mistakes**

- Putting `permit ip any any` first.

---
[Services and Security labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-05-static-nat/README.md)
