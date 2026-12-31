[Switching labs](../) · [Previous lab](../Access-Trunk-Ports/) · Practical 20

# Inter-VLAN routing with router-on-a-stick

**How can HR reach IT and Finance through a single router cable?** R1 uses three 802.1Q subinterfaces on one physical port. Each subinterface serves as the default gateway for one VLAN. The switches keep the broadcast domains separate while R1 forwards packets between them.

**Packet Tracer project name** · `20-Inter-VLAN-Routing.pkt`  
**Fresh build commands** · [R1](R1.txt) · [SW1](SW1.txt) · [SW2](SW2.txt)

## 01 · Build the topology

Connect six PCs to two Cisco 2950-24 switches. Use straight-through cables for the PCs and Cisco 2911 router, and a crossover cable between the switches. Switch0 is SW1, Switch1 is SW2 and Router0 is R1.

![Two switches and six color-coded clients with the new router link still down](images/01-inter-vlan-topology.webp)

| Department | Access port on each switch | SW1 host | SW2 host | Gateway |
|---|---|---|---|---|
| HR · VLAN 10 | Fa0/1 | PC0 · 192.168.10.10 | PC1 · 192.168.10.11 | 192.168.10.1 |
| IT · VLAN 20 | Fa0/3 | PC2 · 192.168.20.10 | PC3 · 192.168.20.11 | 192.168.20.1 |
| Finance · VLAN 30 | Fa0/5 | PC4 · 192.168.30.10 | PC5 · 192.168.30.11 | 192.168.30.1 |

Use mask `255.255.255.0` throughout. Connect SW1 Fa0/24 to SW2 Fa0/24. For this build, connect SW1 Fa0/2 to R1 G0/0.

## 02 · Check the existing VLANs

Starting from [Access & Trunk Ports](../Access-Trunk-Ports/), run these checks on both switches. For a fresh build, use the linked switch files instead.

```text
enable
show vlan brief
show interfaces status
show interfaces trunk
```

Confirm that VLANs 10, 20 and 30 exist and are forwarding on Fa0/24. Check which physical ports actually have cables attached.

![Both switches carry all three VLANs over Fa0/24](images/02-existing-vlan-verification.webp)

## 03 · Configure the router-facing trunk

The early capture shows Fa0/23 configured as a trunk but operationally down. A later SW1 check lists Fa0/2 and Fa0/24 as trunks. Inspect the cable endpoints in Packet Tracer. Use the port connected to R1 in place of Fa0/2 if your wiring differs. Keep Fa0/24 for the inter-switch link.

```text
configure terminal
interface fa0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
write memory
```

![Early check of Fa0/23 showing administrative trunk mode and operational down](images/03-router-trunk-configuration.webp)

## 04 · Activate R1

Open the router CLI. Leave G0/0 unnumbered because the gateways belong to its subinterfaces.

```text
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
 no shutdown
end
show ip interface brief
```

![R1 G0/0 is up with no IP assigned](images/04-router-interface-activation.webp)

On SW1, run `show interfaces trunk` again. If the last section shows **none** for the router port, wait for spanning tree to settle and recheck. If it persists, inspect `show spanning-tree vlan 10` and verify the cable and the allowed VLANs. A trunk can be up before it forwards traffic.

## 05 · Give each VLAN a gateway

On R1, the number after `encapsulation dot1Q` selects the VLAN. Matching the subinterface suffix to that number makes the configuration easier to read.

```text
configure terminal
interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface gigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
interface gigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
write memory
```

![R1 subinterface configuration and saved changes](images/05-router-subinterface-configuration.webp)

## 06–07 · Verify interfaces and routes

Run `show ip interface brief`. All three subinterfaces should show **up/up** with the gateway addresses above.

![R1 lists the three active subinterfaces](images/06-subinterface-verification.webp)

Run `show ip route`. Each **C** entry represents a connected /24 network. Each **L** entry identifies R1’s own /32 address. R1 can reach all three networks directly without a static or default route.

![Connected routes and local gateway addresses on R1](images/07-routing-table-verification.webp)

## 08–10 · Verify traffic from the clients

In **Desktop → IP Configuration**, select **Static** on each PC and enter its address, mask and gateway from the plan.

![PC0, PC2 and PC4 use their respective department gateways](images/08-default-gateway-configuration.webp)

Test the local gateway first. From PC0 ping `192.168.10.1`, from PC2 ping `192.168.20.1`, and from PC4 ping `192.168.30.1`. All three gateways responded on the final attempts.

![Gateway tests from HR, IT and Finance](images/09-gateway-connectivity-test.webp)

From PC0, test two hosts on SW2. These checks exercise both the router link and the switch-to-switch trunk.

```text
ping 192.168.20.11
ping 192.168.30.11
```

![PC0 receives replies from IT and Finance after an initial Finance timeout](images/10-inter-vlan-connectivity.webp)

## 11 · Follow one echo request

In **Simulation**, filter for **ARP** and **ICMP**. Ping PC3 from PC0 and step through the events with **Capture/Forward**.

**PC0 → SW1 → R1 → SW1 → SW2 → PC3**

SW1 appears twice. It sends the request to R1 in VLAN 10 and receives the routed packet back in VLAN 20 over the same cable.

![Simulation event list for PC0 and PC3](images/11-inter-vlan-packet-simulation.webp)

## 12–14 · Compare the headers and ARP table

Open the Router0 event and compare the two PDU tabs for the ICMP echo request with IP ID `0x001d`.

| Field | Inbound | Outbound |
|---|---|---|
| IPv4 source | 192.168.10.10 | 192.168.10.10 |
| IPv4 destination | 192.168.20.11 | 192.168.20.11 |
| TTL | 255 | 254 |
| Ethernet destination | R1 · 0002.4AC9.6E01 | PC3 · 00D0.FF2D.E819 |

[Inbound PDU](images/12-router-inbound-pdu.webp) · [Outbound PDU](images/13-router-outbound-pdu.webp)

R1 decrements the TTL and builds a new Ethernet frame for the outgoing VLAN. The source and destination IP addresses stay the same. Run `show ip arp` on R1 and match PC3’s hardware address to the outbound destination above.

![R1 resolves PC3 on G0/0.20 and lists clients across all three VLANs](images/14-router-arp-table.webp)

## 15 · Reproduce a selective failure

PC0 received an unreachable message from its gateway for PC3, while PC5 still replied. The capture shows the symptom. To reproduce it in Packet Tracer, temporarily disable only the IT subinterface on R1. Leave the parent interface active.

```text
configure terminal
interface gigabitEthernet0/0.20
 shutdown
end
show ip route
```

Repeat the two PC0 tests. Check whether the connected route to `192.168.20.0/24` has disappeared while the Finance route remains.

![IT becomes unreachable from PC0 while Finance still responds](images/15-inter-vlan-routing-failure.webp)

## 16 · Recover and retest

```text
configure terminal
interface gigabitEthernet0/0.20
 no shutdown
end
show ip interface brief
show ip route
```

Confirm the IT route is back, then repeat both tests. The final capture shows replies from both remote hosts. Save R1 with `write memory` and save the Packet Tracer project as `20-Inter-VLAN-Routing.pkt`.

![PC0 reaches both PC3 and PC5 after recovery](images/16-inter-vlan-routing-recovery.webp)
