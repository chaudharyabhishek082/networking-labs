# Lab 03: Subnetting and VLSM

## Topology
![VLSM topology](vlsm-topology.png)

[Download the Packet Tracer file](Day%2015%20Lab%20-%20VLSM.pkt)

## What I practised
- CIDR and prefix lengths
- Calculating subnets, usable hosts, network and broadcast addresses
- Writing subnet masks on Cisco devices
- Variable Length Subnet Masking (VLSM)
- Configuring static routes so all PCs can ping each other

## Practice examples

### Splitting 192.168.10.0/24 into 4 subnets
Borrowed 2 bits, so /24 became /26 (255.255.255.192).

| Department | Network | Usable range | Broadcast |
|---|---|---|---|
| Admin | 192.168.10.0/26 | .1 to .62 | .63 |
| HR | 192.168.10.64/26 | .65 to .126 | .127 |
| IT | 192.168.10.128/26 | .129 to .190 | .191 |
| Sales | 192.168.10.192/26 | .193 to .254 | .255 |

### Finding the subnet of 192.168.10.77/27
- Block size: 32
- Network address: 192.168.10.64
- Broadcast address: 192.168.10.95
- Usable range: 192.168.10.65 to 192.168.10.94

### VLSM from 192.168.1.0/24

| Need | Prefix | Network | Usable range | Broadcast |
|---|---|---|---|---|
| 100 hosts | /25 | 192.168.1.0 | .1 to .126 | .127 |
| 50 hosts | /26 | 192.168.1.128 | .129 to .190 | .191 |
| 20 hosts | /27 | 192.168.1.192 | .193 to .222 | .223 |

## Lab: VLSM with static routes (Day 15)
**Task:** subnet 192.168.5.0/24 for four LANs and the router-to-router link. Give the first usable address to each PC and the last usable address to each router interface, then configure static routes so all PCs can ping each other.

| LAN | Hosts | Prefix | Network | PC | Router interface |
|---|---|---|---|---|---|
| LAN2 | 64 | /25 | 192.168.5.0 | .1 | .126 (R1 G0/1) |
| LAN1 | 45 | /26 | 192.168.5.128 | .129 | .190 (R1 G0/0) |
| LAN3 | 14 | /28 | 192.168.5.192 | .193 | .206 (R2 G0/0) |
| LAN4 | 9 | /28 | 192.168.5.208 | .209 | .222 (R2 G0/1) |
| R1 to R2 | 2 | /30 | 192.168.5.224 | - | .225 (R1), .226 (R2) |

I assigned the largest subnet first, then the next largest, and used a /30 for the point-to-point link.

### Static routes
R1:
- `ip route 192.168.5.192 255.255.255.240 192.168.5.226`
- `ip route 192.168.5.208 255.255.255.240 192.168.5.226`

R2:
- `ip route 192.168.5.128 255.255.255.192 192.168.5.225`
- `ip route 192.168.5.0 255.255.255.128 192.168.5.225`

### How I checked it
- Used `show ip route` on both routers and ping tests between the PCs.

## What I learned
- CIDR replaced the fixed classes (A, B, C) with flexible prefix lengths such as /24 or /27.
- Subnetting splits a network into smaller ones. This reduces wasted addresses, shrinks broadcast domains and makes a network easier to organise.
- Borrowing n bits from the host part gives 2^n subnets. With h host bits left, each subnet has 2^h - 2 usable hosts.
- Network address: set all host bits to 0. Broadcast address: set all host bits to 1. The usable range is everything in between.
- Cisco interfaces need the subnet mask in dotted decimal (for example 255.255.255.0), not the prefix length.
- Point-to-point links between routers usually use /30.
- VLSM allows different subnet sizes in one network. Assign the largest subnet first, then the next largest, to avoid overlap.

## Credit
Lab based on Jeremy's IT Lab free CCNA course on YouTube.
