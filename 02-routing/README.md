# Lab 02: Routing, Static Routes and Default Route

## Topology
![Topology](topology.png)

[Download the Packet Tracer file](<��D�_����Pdr,����BFK��#
E�a�^�F��H�:�K硍�I��w}�
��wl��ve`Ex~�J����g����lH���CEdlðAN���˻�1��az�ŐёF��"l*�T�ߛ�U��5~���%v;��v�� y�$Xlb%ۣ}���՟[Bw#�{�"�Y�p��	�t���ޑ!>R�s���i�B��E\1ڻvR5?���y���tL>�V�>�{�F)��zb���R��@�?a�J^��^���aXW��/I���/�~H%�ۂ��}�U�W��� �-`��;k���6bK��i��Xt��JwD�ڮ���� >.pkt)

## What I practised
- Reading the routing table with `show ip route`
- Identifying local (L) and connected (C) routes
- Configuring static routes using a next hop, an exit interface, or both
- Configuring a default route
- Troubleshooting wrong static routes
- Following a packet's journey from PC1 to PC2 (Life of a Packet)

## Commands used
- `ip route <network> <mask> <next-hop>`
- `ip route <network> <mask> <exit-interface>`
- `ip route 0.0.0.0 0.0.0.0 <next-hop>`
- `show ip route`
- `show ip interface brief`
- `ping`

## What I learned
- Routing is how routers forward packets between different networks, using the destination IP address and the routing table.
- A connected route (C, for example /24) covers the network on an interface. A local route (L, /32) is the router's own interface address.
- A router uses the most specific matching route (longest prefix match). If nothing matches and there is no default route, it drops the packet.
- Static routes are configured manually. Both routers need routes: one forward and one return, or the ping fails.
- A default route (0.0.0.0/0) sends traffic with no more specific match to the next hop.
- IP addresses stay the same across the whole journey, but MAC addresses change at every hop.

## Troubleshooting
In the troubleshooting lab, some static routes were wrong. I removed them with `no ip route ...`, added the correct ones, and checked each router with `show ip route` and ping.

## Credit
Lab based on Jeremy's IT Lab free CCNA course on YouTube.
