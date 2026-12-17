# Understanding Computer Networks
### From Apartments to IP Addresses

A practical introduction to IPv4 addressing, subnetting and routing, inspired by the NetPractice project at 42 Porto.

## Table of Contents

1. [The Apartment Building Analogy](#1-the-apartment-building-analogy)
2. [IPv4 Addressing and CIDR](#2-ipv4-addressing-and-cidr)
3. [Subnetting](#3-subnetting)
4. [Network Communication](#4-network-communication)
5. [Routing and Troubleshooting](#5-routing-and-troubleshooting)
6. [Real-World Applications](#6-real-world-applications)

## 1. The Apartment Building Analogy

Imagine a building with residents in apartments 302, 305 and 308 on the third floor, and 1202, 1205 and 1208 on the twelfth floor.

| Apartment Building | Computer Network |
|---|---|
| Apartment number | IP address |
| Rule for identifying the floor | Subnet mask |
| Corridor | Local network / switch |
| Elevator | Router / gateway |
| Elevator button panel | Routing table |

| Floor | Network | Example host | Gateway |
|---|---|---|---|
| Third | 192.168.3.0/24 | 192.168.3.2 | 192.168.3.1 |
| Twelfth | 192.168.12.0/24 | 192.168.12.2 | 192.168.12.1 |

### Communication within the same subnet

To deliver a packet from apartment 302 to apartment 308, a resident simply walks along the corridor. No elevator is needed.

Similarly, hosts `192.168.3.2/24` and `192.168.3.8/24` can communicate over their local network without a router.

![Communication within the same subnet](assets/same-subnet.gif)

### Communication between different subnets

To reach apartment 1202 from apartment 302, the resident must use the elevator. In a network, a host sends packets destined for another subnet to an appropriate next-hop router.

![Communication between different subnets](assets/different-subnets.gif)

The gateway addresses in our example belong to two interfaces of the same router.

> This analogy is a simplification: subnet masks operate on binary bits, not decimal digits, and routers forward packets rather than transporting hosts.

## 2. IPv4 Addressing and CIDR

An IPv4 address contains 32 bits divided into four octets, each ranging from 0 to 255. The subnet mask separates the network portion from the host portion.

```text
IP address:  192.168.3.2
Binary:      11000000.10101000.00000011.00000010
Subnet mask: 11111111.11111111.11111111.00000000
             |------- Network bits --------| Host
```

CIDR (Classless Inter-Domain Routing) notation expresses the number of network bits. In `192.168.3.2/24`, 24 bits identify the network and eight identify the host.

| CIDR | Subnet Mask | Total Addresses | Usable Hosts* |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

*Conventional subnets reserve network and broadcast addresses. A /31 can be used on point-to-point links; a /32 identifies a single address.*

Private IPv4 ranges are `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. The loopback address `127.0.0.1` allows communication with services on the same machine.

## 3. Subnetting

Subnetting divides a network into smaller logical networks. To calculate the network address, perform a bitwise AND between the IP address and its subnet mask.

### Example: 192.168.3.70/26

The mask is `255.255.255.192`. Only the last octet requires further calculation:

```text
Bit values:  128 64 32 16 8 4 2 1
IP:          01000110  (70)
Mask:        11000000  (192)
             --------
AND result:  01000000  (64)
Broadcast:   01111111  (127)
```

The broadcast address is calculated by setting all host bits to one.

| Property | Value |
|---|---|
| Network | 192.168.3.64/26 |
| Usable hosts | 192.168.3.65 – 192.168.3.126 |
| Broadcast | 192.168.3.127 |
| Total addresses | 64 |
| Usable addresses | 62 |

A `/24` network can be divided into four `/26` subnets:

| Network | Usable Host Range | Broadcast |
|---|---|---|
| 192.168.3.0/26 | .1 – .62 | .63 |
| 192.168.3.64/26 | .65 – .126 | .127 |
| 192.168.3.128/26 | .129 – .190 | .191 |
| 192.168.3.192/26 | .193 – .254 | .255 |

Hosts `192.168.3.10/26` and `192.168.3.70/26` therefore belong to different subnets despite sharing the first three octets.

For a prefix length `n`, the number of host bits is `32 - n`, the total address count is `2^(32 - n)`, and conventional usable hosts equal the total minus two (excluding /31 and /32).

## 4. Network Communication

- **Switch:** connects local devices and forwards Ethernet frames using MAC addresses.
- **Router:** connects IP networks and forwards packets according to its routing table.
- **Default gateway:** the next-hop router used when no more specific route matches.
- **ARP:** resolves a local IPv4 address to its MAC address. For a remote destination, the host resolves the next-hop gateway instead.

```mermaid
flowchart TD
    A["Apartment 302<br/>192.168.3.2/24"] --- S1[Switch A]
    C["Apartment 308<br/>192.168.3.8/24"] --- S1
    S1 --- R["Router<br/>192.168.3.1/24<br/>192.168.12.1/24"]
    R --- S2[Switch B]
    S2 --- D["Apartment 1202<br/>192.168.12.2/24"]
```

IP provides addressing and routing, while TCP and UDP use ports to identify application endpoints. TCP provides reliable, ordered byte-stream delivery; UDP does not guarantee delivery or ordering.

## 5. Routing and Troubleshooting

A routing table specifies destination networks, next hops and outgoing interfaces. For apartment 302:

| Destination | Next Hop | Interface |
|---|---|---|
| 192.168.3.0/24 | Directly connected | eth0 |
| 0.0.0.0/0 | 192.168.3.1 | eth0 |

The router has directly connected routes to `192.168.3.0/24` and `192.168.12.0/24` through its respective interfaces.

Routing uses the **longest prefix match**: a `/24` route takes precedence over a matching `/16` or default `/0` route.

### Connecting two routers

```mermaid
flowchart LR
    A["LAN A<br/>192.168.3.0/24"] --- R1["Router A<br/>10.0.0.1/30"]
    R1 --- R2["Router B<br/>10.0.0.2/30"]
    R2 --- B["LAN B<br/>192.168.12.0/24"]
```

The transit subnet `10.0.0.0/30` provides two usable addresses. Router A needs a route to LAN B via `10.0.0.2`, and Router B needs a return route to LAN A via `10.0.0.1`.

Successful communication requires valid paths in both directions, IP forwarding on the routers and appropriate firewall configuration.

### Troubleshooting

Check interface status, IP addresses, subnet masks, gateways, routing tables and return paths before investigating firewall or application-level issues.

| Linux Command | Purpose |
|---|---|
| `ip addr` | Inspect interfaces and addresses |
| `ip route` | Display routing table |
| `ip route get 192.168.12.2` | Inspect the selected route |
| `ip neigh` | Display neighbouring devices |
| `ping -c 4 192.168.3.1` | Test connectivity |
| `traceroute 192.168.12.2` | Inspect the network path |
| `ss -tuln` | Display listening TCP and UDP sockets |

A failed ping is not conclusive evidence of an unreachable host: ICMP traffic may be filtered.

## 6. Real-World Applications

| Project | Networking Concepts |
|---|---|
| [ft_irc](https://github.com/cmoura-p/ft_irc) | TCP connections, ports, sockets and client-server communication |
| [Inception](https://github.com/cmoura-p/Inception) | Docker bridge networks, service discovery and port publishing |
| [DAKA](https://github.com/djunho/daka) | HTTPS, reverse proxy, container networking and service monitoring |

From walking along a corridor to taking an elevator between floors, the apartment analogy illustrates the distinction between local communication and routing across networks — a foundation for network programming and modern application infrastructure.

---

## Author

[cmoura-p](https://github.com/cmoura-p) — 42 Porto Common Core Graduate.

Original educational material developed with AI assistance to illustrate the networking knowledge acquired through NetPractice.