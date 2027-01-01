**CISCO PACKET TRACER** · [NullPhantom](https://github.com/nullphantom26)

# Ethernet switching labs

Build a switched network, inspect how it forwards frames and troubleshoot connectivity one port at a time.

## [18 · VLAN Configuration](VLAN-Configuration/)

Six PCs share one switch. Can HR, IT and Finance each have their own broadcast domain?

[![One switch serving three color-coded departments](VLAN-Configuration/images/01-vlan-network-setup.webp)](VLAN-Configuration/)

[Build the lab](VLAN-Configuration/) · [SW1 commands](VLAN-Configuration/SW1.txt)

## [19 · Access & Trunk Ports](Access-Trunk-Ports/)

Two switches share one 802.1Q trunk. Why does IT lose connectivity while HR and Finance still work?

[![Two switches and three department pairs](Access-Trunk-Ports/images/01-access-trunk-setup.webp)](Access-Trunk-Ports/)

[Build the lab](Access-Trunk-Ports/) · [SW1 commands](Access-Trunk-Ports/SW1.txt) · [SW2 commands](Access-Trunk-Ports/SW2.txt)

## [20 · Inter-VLAN Routing](Inter-VLAN-Routing/)

One router link serves three gateways. Follow an ICMP request from HR to IT and see why the Ethernet destination changes while the IP destination stays the same.

[![Router-on-a-stick topology](Inter-VLAN-Routing/images/01-inter-vlan-topology.webp)](Inter-VLAN-Routing/)

[Build the lab](Inter-VLAN-Routing/) · [R1](Inter-VLAN-Routing/R1.txt) · [SW1](Inter-VLAN-Routing/SW1.txt) · [SW2](Inter-VLAN-Routing/SW2.txt)

## [21 · Spanning Tree Protocol](Spanning-Tree-Protocol/)

Which port takes over when the direct link to the root fails? Watch SW3 switch paths and return to its original cost after recovery.

[![VLAN 1 after link recovery](Spanning-Tree-Protocol/images/stp-topology.webp)](Spanning-Tree-Protocol/)

[Build the lab](Spanning-Tree-Protocol/) · [SW1](Spanning-Tree-Protocol/SW1.txt) · [SW2](Spanning-Tree-Protocol/SW2.txt) · [SW3](Spanning-Tree-Protocol/SW3.txt)

Ayush Jakhmola · [GitHub](https://github.com/nullphantom26)
