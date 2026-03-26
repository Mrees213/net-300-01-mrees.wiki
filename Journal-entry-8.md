# 📝 Lab Journal Entry – Build-a-Network Challenge 1 (BGP)

## Overview

In this lab, I configured a multi-site network for Foster 202 Co. using Packet Tracer. The topology included Burlington (BTV), Montreal (MTL), and connections to external ISP routers (Vermont ISP and Pacific ISP). The primary objectives were to configure interfaces, implement OSPF internally, and establish BGP routing between autonomous systems.

---

## What I Did

I began by configuring IP addressing across all routers, including point-to-point /30 links between routers and internal subnets for each site. I then configured OSPF within the Foster network to allow internal routing between BTV and MTL.

After verifying internal connectivity, I moved on to configuring BGP on the edge routers:

* BTV Router (AS 3033)
* Vermont ISP (AS 1010)
* Pacific ISP (AS 2054)
* Partner Co (AS 34908)

I configured BGP neighbors using the correct remote AS values and advertised the appropriate networks. I also used redistribution (OSPF → BGP) on the BTV router so that internal routes would be shared externally.

---

## Problems Encountered

### 1. IP Address Overlap Errors

I repeatedly encountered errors such as:

> “192.168.x.x overlaps with FastEthernet…”

This was caused by using incorrect subnet masks (e.g., /22 instead of /30), which made networks overlap across interfaces.

**Fix:**
I corrected all point-to-point links to use `/30 (255.255.255.252)` subnet masks.

---

### 2. Interfaces Assigned to Wrong Networks

At one point, I assigned the correct IP addresses to the wrong interfaces (e.g., Fa0/0 vs Fa0/1). This caused routing failures even though the IPs themselves looked correct.

**Fix:**
I carefully matched each interface to the topology diagram:

* Vermont ISP Fa0/1 → BTV (192.168.2.1)
* Vermont ISP Fa0/0 → Pacific ISP (192.168.1.1)

---

### 3. BGP Commands Not Working

I received multiple “Invalid input detected” errors when entering BGP commands.

**Cause:**
I was entering BGP commands in privileged mode (`Router#`) instead of global configuration mode.

**Fix:**
Used:

```
conf t
router bgp <AS>
```

---

### 4. No Connectivity Between BTV and Vermont ISP

BTV could not ping Vermont ISP (192.168.2.1), which broke all routing.

**Cause:**
The interface was either not configured correctly or not enabled.

**Fix:**
Configured the correct interface and enabled it:

```
interface fa0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
```

---

### 5. One-Way Connectivity (Return Path Failure)

Packets could reach Vermont ISP but failed on return to Pacific ISP.

**Cause:**
Incorrect interface assignments and routing inconsistencies prevented proper return paths.

**Fix:**
Corrected interface mappings and verified routing tables using:

```
show ip route
```

---

## What I Learned

* Small mistakes in subnet masks (especially /30 links) can break entire networks.
* Interface placement matters just as much as IP addressing.
* BGP requires correct configuration mode and proper neighbor relationships.
* End-to-end connectivity depends on both forward and return paths.
* Using commands like `show ip interface brief`, `show ip route`, and `show ip bgp summary` is critical for troubleshooting.

---

## Final Result

After correcting IP addressing, interface assignments, and BGP configuration, I was able to:

* Establish BGP neighbor relationships
* Route traffic between all networks
* Successfully ping across the full topology

---

## Reflection

This lab reinforced how easy it is to break a network with small configuration mistakes. The most important takeaway was learning how to systematically troubleshoot using CLI commands instead of guessing. Once I fixed the interface and addressing issues, the rest of the network began working as expected.
