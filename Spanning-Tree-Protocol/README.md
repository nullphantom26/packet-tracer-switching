[Switching labs](../) · [Previous lab](../Inter-VLAN-Routing/) · Practical 21

# Spanning Tree Protocol on three switches

**How did PC1 reach PC0 after the direct link between their switches went down?** SW3 started forwarding through SW2. Its cost to the root rose from 19 to 38 and returned to 19 when the direct link came back.

**Packet Tracer project name** · `21-Spanning-Tree-Protocol.pkt`  
**Fresh build commands** · [SW1](SW1.txt) · [SW2](SW2.txt) · [SW3](SW3.txt)

*Figures summarize the recorded lab results. They are illustrations, not original Packet Tracer screenshots.*

## 01 · Build the topology

Connect three Cisco 2950-24 switches in a triangle. Use straight-through cables for the PCs and crossover cables between switches. Switch0 is SW1, Switch1 is SW2 and Switch2 is SW3.

![Three PCs and three switches with an amber indicator on Switch1](images/01-stp-topology.webp)

| Switch | Fa0/1 | Fa0/23 | Fa0/24 |
|---|---|---|---|
| SW1 | PC1 | SW2 Fa0/23 | SW3 Fa0/23 |
| SW2 | PC2 | SW1 Fa0/23 | SW3 Fa0/24 |
| SW3 | PC0 | SW1 Fa0/24 | SW2 Fa0/24 |

## 02 · Address the clients

In **Desktop → IP Configuration**, select **Static**. Use mask `255.255.255.0` and leave the gateway unset. All three clients share VLAN 1.

| PC1 on SW1 | PC2 on SW2 | PC0 on SW3 |
|---|---|---|
| 192.168.1.10 | 192.168.1.20 | 192.168.1.30 |

![PC1 configured with 192.168.1.10 and a 24-bit mask](images/02-stp-ip-configuration.webp)

## 03 · Check the trunks and PVST

Run the first block in each switch file. Pause before changing priorities. Check Fa0/23 and Fa0/24 with `show interfaces trunk`, then run `show spanning-tree summary`. SW2 has one blocking port and two forwarding ports.

![All three switches use PVST and short path costs](images/03-pvst-summary.webp)

## 04–05 · Find the original root

Run `show spanning-tree vlan 1` on each switch. All three display priority 32769. SW3 wins because its MAC address is the lowest.

![SW3 identifies itself as root while SW2 blocks Fa0/23](images/04-default-root-election.webp)

| Switch | Bridge MAC | Fa0/23 | Fa0/24 |
|---|---|---|---|
| SW1 | 0090.218B.5A5B | Desg FWD | Root FWD |
| SW2 | 00E0.B075.84BA | Altn BLK | Root FWD |
| SW3 | 0030.F2A9.3B73 | Desg FWD | Desg FWD |

SW1 and SW2 both reach SW3 at cost 19. SW1 has the lower bridge ID, so its end of the shared link forwards.

![SW1 reaches SW3 over Fa0/24 and forwards on Fa0/23](images/05-default-port-roles.webp)

## 06 · Resolve a priority tie

The first attempt set both SW1 and SW2 to 4096. SW1 won on MAC address. To make the election predictable, use the final priorities below.

![First attempt with priority 4096 on both switches](images/06-priority-tie.webp)

| Switch | Command in global configuration mode | VLAN 1 priority |
|---|---|---:|
| SW1 | `spanning-tree vlan 1 priority 4096` | 4097 |
| SW2 | `spanning-tree vlan 1 priority 8192` | 8193 |
| SW3 | `spanning-tree vlan 1 priority 32768` | 32769 |

## 07–09 · Verify the new root and port roles

Run `show spanning-tree vlan 1` again. SW1 reports `This bridge is the root`. Its three connected ports are designated and forwarding.

![SW1 reports root priority 4097 and three designated ports](images/07-sw1-root-bridge.webp)

On SW2, compare **Root ID** with **Bridge ID**. The first identifies SW1 at 4097. The second identifies SW2 at 8193.

![SW2 uses Fa0/23 toward SW1 and remains designated on Fa0/24](images/08-final-priorities.webp)

SW2 and SW3 each have a direct path to SW1. SW2 has the lower bridge ID, so SW3 blocks its end of the SW2–SW3 link.

![SW3 shows Fa0/23 Root FWD and Fa0/24 Altn BLK](images/09-sw3-blocking-port.webp)

## 10 · Test connectivity

From PC1, ping `192.168.1.20` and `192.168.1.30`. From PC2, ping PC0. From PC0, ping PC1. Each test returned four replies with zero loss.

![PC1, PC2 and PC0 receive replies across VLAN 1](images/10-stp-connectivity.webp)

## 11 · Observe STP events

In **Simulation**, filter for **STP**. Use **Capture/Forward** to follow control traffic from Switch0 to both neighboring switches.

![STP events between Switch0, Switch1 and Switch2](images/11-bpdu-simulation.webp)

## 12 · Follow one echo request

Filter for **ARP** and **ICMP**. On PC1, run `ping 192.168.1.30`. Match the device names in the event list to the IOS hostnames.

**PC1 → SW1 → SW3 → PC0**

The echo request crosses the direct link. SW2 does not appear in this path.

![PC1 receives replies from PC0 over Switch0 and Switch2](images/12-icmp-packet-analysis.webp)

## 13–14 · Fail the direct link and follow the backup path

In **Realtime**, start `ping -t 192.168.1.30` on PC1. Disable the direct link on SW3.

```text
configure terminal
interface fastEthernet0/23
 shutdown
end
show spanning-tree vlan 1
```

![The direct link from SW1 to SW3 is down](images/13-link-failure.webp)

**PC1 → SW1 → SW2 → SW3 → PC0**

SW1 remained root. SW3 selected Fa0/24, and PC1 received replies over the two-link path. The capture shows connectivity after convergence. It does not measure the outage duration.

![Direct link down while SW3 uses Fa0/24 at cost 38 and PC1 receives replies](images/14-stp-failover.webp)

## 15 · Restore the direct link

```text
configure terminal
interface fastEthernet0/23
 no shutdown
end
show spanning-tree vlan 1
```

![SW3 reports FastEthernet0/23 and its line protocol back up](images/15-link-restoration.webp)

After convergence, [SW3’s port table](images/09-sw3-blocking-port.webp) confirms that Fa0/23 returned to service and Fa0/24 resumed blocking.

| SW3 | Direct link down | Direct link restored |
|---|---|---|
| Fa0/23 | Down | Root FWD |
| Fa0/24 | Root FWD | Altn BLK |
| Root cost | 38 | 19 |

Repeat the ping from PC1 to PC0. Run `write memory` on each switch and save the project as `21-Spanning-Tree-Protocol.pkt`.
