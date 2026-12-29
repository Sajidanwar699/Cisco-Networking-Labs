# Lab 1: OSPF with Central DHCP, DNS and HTTP

> **Objective:** One DHCP server serves three LANs through DHCP relay; DNS resolves `ccna.com` to the web server.

**Skills:** OSPF, DHCP relay (ip helper-address), DNS A record, HTTP

**Contents:** [Topology](#topology) · [Theory](#theory) · [Addressing](#addressing) · [Configuration](#configuration-steps) · [Verification](#verification) · [Troubleshooting](#troubleshooting)

## Topology

![OSPF with Central DHCP, DNS and HTTP topology](images/topology.png)

OSPF connects the LANs. Pools serve 192.168.1.0, 4.0 and 5.0. DNS is 192.168.4.254 and the web server 192.168.5.254.

## Theory

### DHCP: automatic addressing

DHCP gives a device its IP address, mask, gateway and DNS server. The exchange is **DORA**:
1. **Discover:** the client broadcasts to find a server.
2. **Offer:** the server proposes an address.
3. **Request:** the client asks for it.
4. **Acknowledge:** the server confirms the lease.

It uses UDP ports 67 (server) and 68 (client). A **pool** is the range for one subnet, and a **lease** is the time the address is held.

### DHCP relay

Routers do not forward broadcasts. `ip helper-address <server>` on the client-side interface turns the request into unicast to the server. The router's interface address tells the server which pool to use.

### DNS: names to addresses

People remember `ccna.com`; computers need an IP address. DNS uses port 53. An **A record** maps a name to IPv4, **AAAA** to IPv6 and **CNAME** is an alias.

### HTTP: the web

The browser asks the server for a page over TCP port 80. HTTPS adds encryption on port 443.

### What happens when you open http://ccna.com

1. The PC already has its settings from DHCP.
2. It asks the DNS server for the address of ccna.com.
3. DNS replies 192.168.5.254.
4. The PC opens a TCP connection (SYN, SYN-ACK, ACK) to port 80.
5. It requests the page and the server returns it.

### How it flows

```mermaid
sequenceDiagram
participant P as PC
participant R as Router (relay)
participant D as DHCP server
participant N as DNS server
participant W as Web server
P->>R: DHCP Discover (broadcast)
R->>D: Forwarded as unicast
D->>P: Offer
P->>D: Request
D->>P: Acknowledge
P->>N: Address of ccna.com?
N->>P: 192.168.5.254
P->>W: HTTP request
W->>P: Web page
```

## Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | NIC | DHCP |  |  |
| PC1 | NIC | DHCP |  |  |
| Islamabad | Fa0/1 | 192.168.1.1 | 255.255.255.0 |  |
| Islamabad | S0/0 | 192.168.2.1 | 255.255.255.0 |  |
| Peshawar | Fa0/0 | 192.168.5.1 | 255.255.255.0 |  |
| Peshawar | S0/0 | 192.168.3.1 | 255.255.255.0 |  |
| Peshawar | S0/1 | 192.168.2.2 | 255.255.255.0 |  |
| Lahore | Fa0/1 | 192.168.4.1 | 255.255.255.0 |  |
| Lahore | S0/1 | 192.168.3.2 | 255.255.255.0 |  |
| DHCP | NIC | 192.168.1.254 | 255.255.255.0 | 192.168.1.1 |
| DNS Server2 | NIC | 192.168.4.254 | 255.255.255.0 | 192.168.4.1 |
| Http | NIC | 192.168.5.254 | 255.255.255.0 | 192.168.5.1 |
| PC2 | NIC | DHCP |  |  |

## Configuration steps

Build it from an empty workspace, or open the finished [dhcp-dns-http.pkt](dhcp-dns-http.pkt). The same commands are in [PRACTICE.txt](PRACTICE.txt).

**Step 1.** Add the devices and cable them.

| From | To |
|---|---|
| Islamabad S0/0 | Peshawar S0/1 |
| Peshawar S0/0 | Lahore S0/1 |
| PC0 Fa0 | Switch0 Fa0/1 |
| Switch0 Fa0/2 | Islamabad Fa0/1 |
| Lahore Fa0/1 | Switch1 Fa0/2 |
| Switch1 Fa0/1 | PC1 Fa0 |
| Switch0 Fa0/3 | DHCP Fa0 |
| Switch1 Fa0/4 | DNS Server2 Fa0 |
| Peshawar Fa0/0 | Switch2 Fa0/1 |
| Switch2 Fa0/2 | Http Fa0 |
| Switch2 Fa0/3 | PC2 Fa0 |

**Step 2.** Set the PCs and servers (Desktop > IP Configuration).

- PC0: choose DHCP (after the routers and DHCP server are ready)
- PC1: choose DHCP (after the routers and DHCP server are ready)
- DHCP: IP 192.168.1.254  Mask 255.255.255.0  Gateway 192.168.1.1  DNS 192.168.4.254
- DNS Server2: IP 192.168.4.254  Mask 255.255.255.0  Gateway 192.168.4.1  DNS 192.168.4.254
- Http: IP 192.168.5.254  Mask 255.255.255.0  Gateway 192.168.5.1  DNS 192.168.4.254
- PC2: choose DHCP (after the routers and DHCP server are ready)

**Step 3.** Configure **Islamabad**.

```text
enable
configure terminal
hostname Islamabad

interface FastEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

interface Serial0/0
 ip address 192.168.2.1 255.255.255.0
 clock rate 64000
 no shutdown
exit

router ospf 10
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
exit

end
write memory
```

**Step 4.** Configure **Peshawar**.

```text
enable
configure terminal
hostname Peshawar

interface FastEthernet0/0
 ip address 192.168.5.1 255.255.255.0
 ip helper-address 192.168.1.254
 no shutdown
exit

interface Serial0/0
 ip address 192.168.3.1 255.255.255.0
 clock rate 64000
 no shutdown
exit

interface Serial0/1
 ip address 192.168.2.2 255.255.255.0
 no shutdown
exit

router ospf 10
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.5.0 0.0.0.255 area 0
exit

end
write memory
```

**Step 5.** Configure **Lahore**.

```text
enable
configure terminal
hostname Lahore

interface FastEthernet0/1
 ip address 192.168.4.1 255.255.255.0
 ip helper-address 192.168.1.254
 no shutdown
exit

interface Serial0/1
 ip address 192.168.3.2 255.255.255.0
 no shutdown
exit

router ospf 10
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
exit

end
write memory
```

**Step 6.** Set up the server services.

```text
 DHCP server > Services > DHCP (turn On). Create three pools, DNS 192.168.4.254, 100 users:
   Gateway 192.168.1.1  Start 192.168.1.100  Mask 255.255.255.0
   Gateway 192.168.4.1  Start 192.168.4.100  Mask 255.255.255.0
   Gateway 192.168.5.1  Start 192.168.5.100  Mask 255.255.255.0
   (edit the built-in serverPool for the 192.168.1.0 network)
 DNS server > Services > DNS: On, A record ccna.com -> 192.168.5.254
 Web server > Services > HTTP: On
```

## Verification

Wait for links and routing to come up, then run these tests.

**Test 1.** On **PC0 / PC1 / PC2**, run `ipconfig /renew`

Expected: Address from the 192.168.1.x, .4.x or .5.x pool

**Test 2.** On **PC0**, run `browse http://ccna.com`

Expected: Page loads

## Troubleshooting

- A 169.254.x.x address means DHCP failed.
- If a ping to the IP works but the name does not, check DNS.
- If nothing works from another subnet, check the server's gateway.

**Common mistakes**

- Missing the helper address on a LAN interface.
- Wrong gateway on a server.

---
[Services and Security labs](../README.md) · [All labs](../../README.md) · [Next lab](../lab-02-standard-acl/README.md)
