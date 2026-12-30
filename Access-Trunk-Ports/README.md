[Switching labs](../) / [18 · VLAN Configuration](../VLAN-Configuration/) / **19 · Access & Trunk Ports**

# Three VLANs across two switches

**Why did IT lose connectivity while HR and Finance kept working?** Both switches shared one active 802.1Q trunk. Removing VLAN 20 from the allowed list on SW1 interrupted only the IT pair. Restoring it brought PC2 and PC3 back into contact.

[SW1 configuration](SW1.txt) · [SW2 configuration](SW2.txt) · [Failure and recovery](#failure-and-recovery)

## 01 · Cable the network

Use two Cisco 2950-24 switches and six PCs. Connect the PCs with straight-through cables and connect **Fa0/24 on SW1 to Fa0/24 on SW2** with a crossover cable. Switch0 is SW1 and Switch1 is SW2.

![HR, IT and Finance each have one PC on either side of the trunk](images/01-access-trunk-setup.webp)

Use this wiring and addressing plan for a fresh build. In **Desktop → IP Configuration**, choose **Static** and use mask `255.255.255.0`. Leave the default gateway unset. There is no router in this lab.

| Department | VLAN | Access port on each switch | SW1 client | SW2 client |
|---|---:|---|---|---|
| HR · blue | 10 | Fa0/1 | PC0 · 192.168.10.10 | PC1 · 192.168.10.11 |
| IT · green | 20 | Fa0/3 | PC2 · 192.168.20.10 | PC3 · 192.168.20.11 |
| Finance · yellow | 30 | Fa0/5 | PC4 · 192.168.30.10 | PC5 · 192.168.30.11 |

## 02 · Create the VLANs and assign access ports

Run this block on each switch. Change the hostname to **SW2** on the right. To observe the baseline in step 03, leave the trunk configuration until step 04.

```text
enable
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
interface fa0/1
 switchport mode access
 switchport access vlan 10
 exit
interface fa0/3
 switchport mode access
 switchport access vlan 20
 exit
interface fa0/5
 switchport mode access
 switchport access vlan 30
 exit
interface fa0/24
 switchport mode access
 switchport access vlan 1
end
show vlan brief
show interfaces status
```

Check the physical connections against the VLAN table. For example, if Fa0/1 belongs to HR but the HR cable is on Fa0/2 in VLAN 1, move the cable to Fa0/1.

![SW2 lists Fa0/1 in HR, Fa0/3 in IT and Fa0/5 in Finance](images/02-sw2-vlan-configuration.webp)

## 03 · Test the link before trunking

From PC0, run `ping 192.168.10.11`. With the uplink explicitly set to access VLAN 1 for this baseline, VLAN 10 has no path between switches. A green link light indicates physical connectivity only.

![PC0 cannot reach PC1 before the trunk is configured](images/03-before-trunk-connectivity.webp)

## 04 · Enable the trunk on both ends

Run the following on **both switches** from privileged mode. Wait for spanning tree to settle.

```text
configure terminal
interface fa0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
write memory
show interfaces trunk
```

Check that Fa0/24 is **trunking** with **802.1Q** and native VLAN **1**. VLANs 10, 20 and 30 should appear in all three lists — allowed, active and forwarding.

![Both switches show the three department VLANs forwarding on Fa0/24](images/04-trunk-verification.webp)

The earlier CDP output shows different ports before recabling. Use `show cdp neighbors` after the update to confirm the current uplink at each end.

## 05 · Compare access and trunk modes

```text
show interfaces fa0/1 switchport
show interfaces fa0/24 switchport
```

Fa0/1 carries untagged HR traffic from a PC. Fa0/24 carries tagged frames for all three departments. Read **Operational Mode** to determine how the interface is currently working.

![SW1 Fa0/24 operates as a dot1q trunk with VLANs 10, 20 and 30 enabled](images/05-trunk-port-details.webp)

## 06 · Test each department

| Source | Command | Peer | Observed after trunk setup |
|---|---|---|---|
| PC0 | `ping 192.168.10.11` | PC1 | Replies |
| PC2 | `ping 192.168.20.11` | PC3 | Replies |
| PC4 | `ping 192.168.30.11` | PC5 | Replies |

![The final tests in all three windows show successful same-VLAN communication](images/06-same-vlan-across-switches.webp)

## 07 · Check cross-VLAN isolation

From PC0, compare the HR result with `ping 192.168.20.11` and `ping 192.168.30.11`. Both remote subnets time out. The trunk extends each VLAN across the switches. Communication between subnets requires Layer 3 routing.

![PC0 reaches its HR peer while IT and Finance time out](images/07-cross-vlan-isolation.webp)

## 08 · Read the MAC address table

On SW1, run `show mac-address-table`. For each department, look for a local address on its access port and a remote address on Fa0/24. SW1 learns the source MAC and VLAN of each incoming frame, so several VLANs can share the same physical uplink.

![SW1 learns remote HR, IT and Finance addresses on Fa0/24](images/08-trunk-mac-address-table.webp)

## 09 · Trace ARP and ICMP

In **Simulation → Edit Filters**, select ARP and ICMP. On PC0, enter these as two separate commands.

```text
arp -d
ping 192.168.10.11
```

Use **Capture/Forward** to follow the ARP request. Expect SW1 to carry the request across the trunk in VLAN 10 and SW2 to forward it to PC1. The IT and Finance ports should see no copy. The screenshot shows the successful retry after clearing ARP. Inspect the simulation events separately to see frame forwarding.

![PC0 clears the ARP cache and reaches PC1](images/09-trunk-packet-analysis.webp)

## Failure and recovery

### 10 · Exclude IT from the trunk

Return to **Realtime**. On **SW1 only**, replace the allowed list temporarily. Leave SW2 unchanged.

```text
configure terminal
interface fa0/24
 switchport trunk allowed vlan 10,30
end
show interfaces trunk
```

Repeat the three tests from step 06. HR and Finance still receive replies, while PC2 loses contact with PC3. The working pairs show that the shared link is still carrying traffic. Check VLAN 20 on both ends before replacing the cable.

![PC2 times out while PC0 and PC4 still reach their peers](images/10-trunk-allowed-vlan-failure.webp)

### 11 · Restore VLAN 20

On SW1, restore the full list and verify the forwarding state.

```text
configure terminal
interface fa0/24
 switchport trunk allowed vlan 10,20,30
end
show interfaces trunk
write memory
```

On PC2, repeat `ping 192.168.20.11`. The first retry shows partial recovery. The final test receives all four replies, and SW1 lists VLAN 20 again.

![SW1 restores the allowed list and PC2 regains connectivity to PC3](images/11-trunk-recovery.webp)

**Troubleshooting rule:** When only one department fails, compare that VLAN’s access ports and trunk membership on both switches. When every department fails, check the common uplink first.
