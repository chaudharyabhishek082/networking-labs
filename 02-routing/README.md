# Lab 02: Routing, Static Routes and Default Route

## Topology
![Topology](configurestaticroute.png)

[Download the Packet Tracer file](Configuring%20static%20routes.pkt)

## What I practised in Routing
- Reading the routing table with `show ip route`
- Identifying local (L) and connected (C) routes
- Configuring static routes using a next hop, an exit interface, or both
- Configuring a default route
- Troubleshooting wrong static routes
- Following a packet's journey from PC1 to PC2 (Life of a Packet)

## Commands used
- `ip route <network> <mask> <next-hop>`
- `ip route <network> <mask> <exit-interface>`
- `ip route <network> <mask> <exit-interface> <next-hop>`
- `ip route 0.0.0.0 0.0.0.0 <next-hop>`
- `show ip route`
- `show ip interface brief`
- `ping`

## What I learned
- Routing is how routers forward packets between different networks. A router uses the destination IP address and its routing table to choose the best path for each packet.
- A connected route (C, for example /24) covers the network on an interface. A local route (L, /32) is the router's own interface address.
- A router uses the most specific matching route (longest prefix match). If nothing matches and there is no default route, it drops the packet.
- For networks that are not directly connected, I configured static routes manually. Every router needs a route to each remote network it can't reach directly, and the return path must exist too, or the ping fails.
- A default route (0.0.0.0/0) is used when no more specific route matches. It sends the packet to the next hop, which is usually the router leading to the internet.
- While a packet travels from one PC to another across several routers, the source and destination IP addresses stay the same for the whole journey, but the MAC addresses change at every hop.

## Troubleshooting
In the troubleshooting lab, some static routes were wrong. I removed them with `no ip route ...`, added the correct ones, and checked each router with `show ip route` and ping.

## Credit
Lab based on Jeremy's IT Lab free CCNA course on YouTube.
