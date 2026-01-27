
---

# **Tech Journal Entry – Lab 2-1 Subnet Design**

## Overview

In this lab, I designed and implemented a subnetted network for a school environment using VLANs, trunking, and inter-VLAN routing in Cisco Packet Tracer. The goal was to separate traffic logically using VLANs while allowing controlled communication between them through a multilayer core switch. Edge switches were configured for access ports, trunk links were established between switches, and routing was enabled on the East Core switch to allow communication across VLANs.

---

## Cisco IOS Modes and Navigation

Cisco switches use different configuration modes, each identified by the command prompt:

* `>` indicates **User EXEC mode**
* `#` indicates **Privileged EXEC mode**
* `(config)#` indicates **Global Configuration mode**
* `(config-if)#` indicates **Interface Configuration mode**

### Commands used to move between modes:

```bash
enable
conf t
exit
```

* `enable` moves the device into privileged EXEC mode.
* `conf t` (configure terminal) allows global configuration changes.
* `exit` returns to the previous mode.

---

## VLAN Creation and Naming

VLANs were created on edge switches and both core switches to allow VLAN traffic to traverse trunk links.

```bash
vlan 100
name FacStaff

vlan 110
name Student

vlan 130
name StuLab1

vlan 140
name StuLab2
```

* `vlan` creates a VLAN.
* `name` assigns a descriptive label for easier identification.

---

## Access Port Configuration (Edge Switches)

Ports connected to end devices were configured as access ports and assigned to specific VLANs.

```bash
interface range fastethernet 0/4-12
switchport mode access
switchport access vlan 100
```

* `interface range` allows configuring multiple ports at once.
* `switchport mode access` forces ports to carry traffic for a single VLAN.
* `switchport access vlan 100` assigns those ports to VLAN 100.

---

## Trunk Port Configuration

Trunk ports were configured to carry multiple VLANs between switches.

### On Core Switches (3560):

```bash
interface gig0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
no shutdown
```

* `switchport trunk encapsulation dot1q` specifies IEEE 802.1Q tagging.
* `switchport mode trunk` enables trunking.
* `switchport trunk allowed vlan 100,110,130,140` restricts the trunk to specific VLANs.
* `no shutdown` enables the interface.

### On Edge Switches (2960):

```bash
switchport trunk allowed vlan 100,110,130,140
```

Edge switches do not require the encapsulation command because they only support 802.1Q.

---

## Enabling Inter-VLAN Routing (East Core Only)

The East Core switch was configured as a multilayer switch to route traffic between VLANs.

```bash
ip routing
```

This command enables Layer-3 routing on the switch.

---

## SVI (VLAN Interface) Configuration

VLAN interfaces were created on the East Core switch to act as default gateways.

```bash
ip address 10.24.200.1 255.255.252.0
```

* `ip address` assigns an IP address and subnet mask to a VLAN interface.
* This IP is used by hosts as their default gateway.

---

## Verification and Troubleshooting Commands

The following commands were used to verify configurations and troubleshoot issues:

```bash
show run | include ip routing
```

* Confirms whether IP routing is enabled.

```bash
show interfaces trunk
```

* Displays trunk ports, allowed VLANs, and trunk status.

```bash
no shutdown
```

* Ensures an interface is administratively enabled.

---

## Summary

This lab demonstrated the importance of proper VLAN creation, trunk configuration, and inter-VLAN routing. Troubleshooting revealed that VLANs must exist on all switches participating in trunking, even if routing is only performed on one core switch. By verifying trunk status and VLAN presence, full end-to-end connectivity was successfully achieved.

---

---

# **Command Explanation Section (Answered Directly)**

### `enable`

Moves the device into privileged EXEC mode, allowing access to configuration commands.

### `conf t`

Places the device into global configuration mode.

### `vlan` / `name`

Creates a VLAN and assigns it a descriptive name.

### `interface range fastethernet 0/4-12`

Allows multiple interfaces to be configured at the same time.

### `switchport trunk encapsulation dot1q`

Specifies the trunk encapsulation method (required on multilayer switches).

### `switchport mode trunk`

Configures an interface to operate as a trunk.

### `switchport trunk allowed vlan 100,110,130,140`

Limits trunk traffic to only the specified VLANs.

### `ip routing`

Enables Layer-3 routing on a multilayer switch.

### `ip address 10.24.200.1 255.255.252.0`

Assigns an IP address and subnet mask to a VLAN interface.

### `interface gig0/1`

Selects the GigabitEthernet interface for configuration.

### `no shutdown`

Activates an interface that is administratively disabled.

### `show run | include ip routing`

Verifies whether routing is enabled on the device.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-58c1b40b-7fff-4156-566d-d0ab1536ff26"><div dir="ltr" style="margin-left:0pt;" align="left">
VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address
-- | -- | -- | -- | -- | --
1 | Management | 250 | 10.24.1.0/24 | 255.255.255.0 | 10.24.1.1
100 | FacStaff | 200 | 10.24.100.0/24 | 255.255.255.0 | 10.24.100.1
110 | Student | 450 | 10.24.110.0/23 | 255.255.254.0 | 10.24.110.1
130 | StuLab1 | 35 | 10.24.130.0/26 | 255.255.255.192 | 10.24.130.1
140 | StuLab2 | 35 | 10.24.140.64/26 | 255.255.255.192 | 10.24.140.65
200 | StuWireless | 900 | 10.24.200.0/22 | 255.255.252.0 | 10.24.200.1
210 | FSWireless | 650 | 10.24.210.0/22 | 255.255.252.0 | 10.24.210.1

</div></b><!--EndFragment-->
</body>
</html>