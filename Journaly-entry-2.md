

---

# **Tech Journal Entry: DHCP in Packet Tracer**

## **Purpose**

The purpose of this configuration was to implement a centralized DHCP server in Packet Tracer to automatically assign IP addresses to end-user devices across multiple VLANs. This replaces manual static IP assignment and supports scalability for future labs.

---

## **Overview of DHCP Design**

* A single DHCP server (**DHCP-01**) provides IP addressing for:

  * Management VLAN
  * Faculty/Staff VLAN
  * Student VLAN
  * Lab VLANs
* The multilayer switch (**East-Core-Switch**) acts as the router for all VLANs.
* DHCP relay (`ip helper-address`) is required because DHCP requests are broadcasts and cannot cross Layer-3 boundaries without assistance.

---

## **Configuring the DHCP Server**

### **Enabling DHCP Service**

1. Click the server device and rename it **DHCP-01**
2. Navigate to **Services → DHCP**
3. Set **Service = ON**

---

### **Working with `serverPool` (Management VLAN)**

* The default `serverPool` cannot be removed and was used for the Management VLAN.
* Configuration included:

  * Default Gateway: Management VLAN SVI IP
  * Start IP Address: `.100` (to avoid conflicts with infrastructure)
  * Subnet Mask: Matching the management subnet
  * Maximum Users: Set based on subnet requirements
  * DNS and TFTP left at `0.0.0.0`

This pool provides DHCP leases for management-level clients.

---

### **Creating Additional DHCP Pools**

Separate DHCP pools were created for each user VLAN to ensure proper IP assignment.

Steps to create a pool:

1. In **Services → DHCP**, click **Add**
2. Enter a unique Pool Name (e.g., `FacStaff`, `Student`, `Lab1`, `Lab2`)
3. Configure:

   * Default Gateway: VLAN SVI IP (e.g., `10.24.100.1`)
   * Subnet Mask: Matching the VLAN subnet
   * Start IP Address: `.20`, `.50`, or `.100`
   * Maximum Users: Based on subnet sizing
   * DNS and TFTP: `0.0.0.0`
4. Click **Save**

Each VLAN requires its own DHCP pool.

---

## **Configuring DHCP Relay (ip helper-address)**

Because DHCP requests are broadcasts, the multilayer switch must forward them to the DHCP server.

The following command was applied to each VLAN interface that required DHCP:

```bash
interface vlan <VLAN_ID>
 ip helper-address <DHCP_SERVER_IP>
```

Example:

```bash
interface vlan 100
 ip helper-address 10.24.1.4
```

This configuration was repeated for all user VLANs.

### **Management VLAN Consideration**

Although VLAN 1 is the default VLAN, management traffic in this topology used **VLAN 2**. As a result, `ip helper-address` was also configured on **VLAN 2** to allow management-level clients to obtain DHCP addresses.

---

## **Configuring Clients to Use DHCP**

All end-user devices (PCs and laptops) were changed from static IP addressing to DHCP:

1. Desktop → IP Configuration
2. Select **DHCP**
3. Verify the device receives:

   * Correct IP address
   * Correct subnet mask
   * Correct default gateway

Infrastructure devices (switches, routers, servers) remained statically addressed.

---

## **Verification and Testing**

* Verified DHCP server reachability using:

  ```bash
  ping <DHCP_SERVER_IP>
  ```
* Verified client DHCP assignment using:

  ```bash
  ipconfig
  ipconfig /renew
  ```
* Confirmed cross-VLAN connectivity using `ping` between devices on different VLANs.

---

## **Issues Encountered and Resolution**

* **Issue:** DHCP request failed on clients
  **Cause:** Management VLAN was not configured with DHCP relay
  **Resolution:** Added `ip helper-address` to the management VLAN interface

* **Issue:** VLAN 1 existed but had no IP address
  **Observation:** VLAN 1 is default but does not automatically act as a routed interface
  **Resolution:** Ensured DHCP relay was applied to the actual management VLAN (VLAN 2)

This reinforced the importance of aligning DHCP relay configuration with the actual Layer-3 design.

---

## **Key Takeaways**

* DHCP pools must match VLAN subnets exactly
* `serverPool` is typically used for management networks
* `ip helper-address` is required on every routed VLAN that needs DHCP
* End-user devices should use DHCP, while infrastructure devices remain static

--