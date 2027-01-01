[Switching labs](../) · [Previous lab](../Inter-VLAN-Routing/) · Practical 21

# Spanning Tree Protocol on three switches

**What changes when the direct path to the root fails?** SW3 moves from Fa0/23 to Fa0/24. Its root cost doubles from 19 to 38, then returns to 19 after restoration.

**Packet Tracer project name** · `21-Spanning-Tree-Protocol.pkt`  
**Fresh build commands** · [SW1](SW1.txt) · [SW2](SW2.txt) · [SW3](SW3.txt)

## 01 · Cable the triangle

Use three Cisco 2950-24 switches. Connect each PC to Fa0/1 with straight-through copper. Use crossover cables between switches. The diagram uses IOS hostnames and Packet Tracer labels.

![Restored VLAN 1 topology with SW3 Fa0/24 blocking](images/stp-topology.webp)

## 02 · Address the clients

Use mask 255.255.255.0 and leave the gateway unset. The PC1 configuration and the simulated destination PC0 establish the endpoint mapping. PC2 is inferred from the remaining address and ping tests.

| Client | VLAN 1 access port | IPv4 |
|---|---|---|
| PC1 | SW1 Fa0/1 | 192.168.1.10 |
| PC2 | SW2 Fa0/1 | 192.168.1.20 |
| PC0 | SW3 Fa0/1 | 192.168.1.30 |

## 03 · Check PVST and trunks

Run the first block of each command file on all switches before applying priorities. Check `show interfaces trunk` for Fa0/23 and Fa0/24. The captured `show spanning-tree summary` shows PVST, short costs and one blocking port on SW2. The full trunk table was outside the capture.

## 04–05 · Compare the default bridge IDs

Run `show spanning-tree vlan 1` after convergence. All three priorities were 32769. SW3 won with the lowest MAC. SW1 and SW2 each reached it directly at cost 19.

| Switch | MAC | Fa0/23 | Fa0/24 |
|---|---|---|---|
| SW1 | 0090.218B.5A5B | Desg FWD | Root FWD |
| SW2 | 00E0.B075.84BA | Altn BLK | Root FWD |
| SW3 | 0030.F2A9.3B73 | Desg FWD | Desg FWD |

## 06–09 · Change the root

Apply the second block on each switch. In the first attempt SW1 and SW2 both used 4096, so the lower MAC on SW1 broke the tie. The final configuration gives SW2 a priority of 8192. VLAN 1 adds one to each configured value.

| Switch | Configured | Effective | Fa0/23 | Fa0/24 |
|---|---:|---:|---|---|
| SW1 | 4096 | 4097 | Desg FWD | Desg FWD |
| SW2 | 8192 | 8193 | Root FWD | Desg FWD |
| SW3 | 32768 | 32769 | Root FWD | Altn BLK |

All three reported root MAC `0090.218B.5A5B`. SW2 and SW3 both had cost 19. SW2 won the shared segment because it had the lower bridge ID.

## 10 · Test connectivity

Each captured ping returned four replies with zero loss. PC1 tested .20 and .30, PC2 tested .30 and PC0 tested .10.

## 11–12 · Trace control and data traffic

Filter for STP in Simulation mode to see control events. The capture shows the event list only. Switch to ARP and ICMP and ping 192.168.1.30 from PC1. The trace follows PC1 → Switch0 → Switch2 → PC0 and returns along the same links.

## Failure and recovery

### 13–14 · Remove the direct path

On PC1 run `ping -t 192.168.1.30`. On SW3 run the following commands in the isolated lab.

```cisco
configure terminal
interface fa0/23
shutdown
end
show spanning-tree vlan 1
```

The direct link went down. SW3 still listed SW1 as root and selected Fa0/24 as Root FWD at cost 38 (19 + 19). Replies were visible after convergence. The capture does not establish the interruption duration.

### 15 · Restore Fa0/23

```cisco
configure terminal
interface fa0/23
no shutdown
end
```

After convergence, SW3 showed Fa0/23 Root FWD at cost 19 and Fa0/24 Altn BLK. To verify client traffic after restoration, repeat `ping 192.168.1.30` on PC1. Save the restored switch configuration with `write memory`.

```mermaid
flowchart TD
 A[Compare priorities] --> B{Tie?}
 B -->|Yes| C[Lowest MAC wins]
 B -->|No| D[Lowest priority wins]
 C --> E[Select root and designated ports]
 D --> E
 E --> F[Block the alternate path]
 F --> G[Direct link fails]
 G --> H[SW3 forwards via SW2 · cost 38]
 H --> I[Restore link and verify cost 19]
 style H fill:#fef3c7,color:#78350f,stroke:#b45309
```
