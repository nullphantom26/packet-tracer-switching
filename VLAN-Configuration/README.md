[← Switching labs](../) · Practical 18 · Cisco Packet Tracer

# VLAN configuration on a single switch

**Why can two PCs lose contact even when their IP addresses and cables stay the same?** Assign six access ports to three VLANs, then move one port and trace what happens to ARP.

[SW1 configuration](SW1.txt) · [Connectivity tests](#connectivity-tests) · [Troubleshooting](#troubleshooting)

## Build the network

### 01 · Connect the PCs

Use one Layer 2 switch and six PC-PT devices. Connect each PC’s FastEthernet0 to the switch with a copper straight-through cable. The colors label the departments. The access ports determine VLAN membership.

![Blue HR, green IT and yellow Finance connected to Switch0](images/01-vlan-network-setup.webp)

### 02 · Assign static addresses

Use this addressing plan to reproduce the lab. Open **Desktop → IP Configuration → Static** on each PC. Use mask `255.255.255.0` and leave the gateway and DNS unset. This topology has no router.

| VLAN | Department | First PC | Second PC | SW1 ports, in order |
|---|---|---|---|---|
| 10 | HR | PC0 · 192.168.10.10 | PC1 · 192.168.10.11 | Fa0/1, Fa0/2 |
| 20 | IT | PC2 · 192.168.20.10 | PC3 · 192.168.20.11 | Fa0/3, Fa0/4 |
| 30 | Finance | PC4 · 192.168.30.10 | PC5 · 192.168.30.11 | Fa0/5, Fa0/6 |

![PC1 configured with 192.168.10.11 and a 24-bit mask](images/02-ip-configuration.webp)

## Configure SW1

### 03 · Inspect the default VLAN

Open **Switch0 → CLI** and run the following commands.

```text
enable
show vlan brief
```

![All six connected access ports initially belong to VLAN 1](images/03-default-vlan.webp)

### 04 · Create the three VLANs

```text
configure terminal
hostname SW1
vlan 10
 name HR
 exit
vlan 20
 name IT
 exit
vlan 30
 name FINANCE
 exit
end
show vlan brief
```

All three VLANs now appear as active. The six PC ports still belong to VLAN 1 until the next step.

![HR, IT and FINANCE created with empty port lists](images/04-vlan-creation.webp)

### 05 · Assign the access ports

```text
configure terminal
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
 exit
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
 exit
interface range fa0/5 - 6
 switchport mode access
 switchport access vlan 30
end
write memory
show vlan brief
```

![SW1 saves the access port assignments](images/05-vlan-port-assignment.webp)

### 06 · Verify a port

Run `show interfaces fa0/1 switchport`. Look for **Operational Mode** set to **static access** and **Access Mode VLAN** set to **10 (HR)**. Check the other port pairs against the table above.

![Fa0/1 in static access mode for HR](images/06-access-port-verification.webp)

## Connectivity tests

### 07 · Reach a different PC in each VLAN

Open **Desktop → Command Prompt** on the source PC. Each test should reach the other PC in its department.

| Source | Command | Destination |
|---|---|---|
| PC0 | `ping 192.168.10.11` | PC1 |
| PC2 | `ping 192.168.20.11` | PC3 |
| PC4 | `ping 192.168.30.11` | PC5 |

![PC1 local address check and successful IT and Finance peer tests](images/07-same-vlan-connectivity.webp)

The left window shows PC1 pinging its own address. The ARP test in step 10 shows the HR test from PC0.

### 08 · Compare traffic across subnets

From PC1, try `ping 192.168.20.10` and `ping 192.168.30.10`. Both destinations are outside PC1’s subnet. The timeouts are expected because no gateway provides inter-VLAN routing. To isolate the effect of VLAN membership alone, keep both HR addresses unchanged in step 11.

![PC1 cannot reach the IT and Finance subnets](images/08-inter-vlan-isolation.webp)

### 09 · Inspect MAC learning

Run `show mac-address-table` on SW1. The capture shows dynamic entries for VLAN 20 on Fa0/3–4 and VLAN 30 on Fa0/5–6. Generate traffic between PC0 and PC1, then repeat the command to check VLAN 10. SW1 learns a source MAC address when a frame enters a port.

![Four dynamic entries across IT and Finance](images/09-vlan-mac-address-table.webp)

### 10 · Trace ARP

Select **Simulation → Edit Filters** and keep ARP and ICMP. On PC0, run the following commands.

```text
arp -d
ping 192.168.10.11
```

Use **Capture/Forward** to inspect the ARP request. With only two active HR ports, expect SW1 to flood the request from Fa0/1 to Fa0/2 only. The screenshot confirms PC0 reached PC1 after clearing ARP. Inspect the event list to verify which ports received the broadcast.

![PC0 clears ARP and reaches PC1](images/10-vlan-arp-broadcast.webp)

## Troubleshooting

### 11 · Reproduce a wrong VLAN assignment

In the simulation, temporarily move PC1’s port to IT. Leave the PC addresses unchanged. This is one way to reproduce the timeout shown below. The capture does not show which switch command caused it.

```text
configure terminal
interface fa0/2
 switchport access vlan 20
end
show vlan brief
```

On PC0, repeat the two commands from step 10. PC0 still considers PC1 local, but its ARP request stays in VLAN 10. PC1 is now in VLAN 20 and cannot answer it.

![PC0 reaches PC1 before the fault and times out on the next test](images/11-vlan-misconfiguration.webp)

### 12 · Restore HR and verify the path

```text
configure terminal
interface fa0/2
 switchport access vlan 10
end
show vlan brief
show interfaces fa0/2 switchport
```

Confirm Fa0/1 and Fa0/2 are both in VLAN 10. From **PC0**, clear ARP and ping `192.168.10.11` again. From **PC1**, ping `192.168.10.10`. Once the peer tests succeed, run `write memory` on SW1.

![PC1 confirms its own IPv4 address and pings that same address](images/12-vlan-recovery.webp)

**Verification status:** The final capture checks PC1’s own IP. A successful ping from PC0 to PC1 after the correction is still needed to document recovery across the switch.
