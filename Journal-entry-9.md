
---

# 📘 **TECH JOURNAL — NET-330 Lab 11-1: Access Control Lists (ACLs)**

**Name:** Morgan
**Course:** NET-330
**Lab:** ACL Activity (Packet Tracer)

---

## 🧠 **Commands to Configure Standard and Extended ACLs**

### 🔹 Standard ACL (Router3)

```bash
ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any

interface serial 0/0/0
ip access-group STND-1 in
```

---

### 🔹 Extended ACL (Router2)

```bash
ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any

interface serial 0/0/0
ip access-group EXTEND-1 out
```

---

### 🔹 VTY Line ACL (Router1)

```bash
ip access-list standard STND-2
permit 10.2.2.0 0.0.0.3
permit 192.168.30.0 0.0.0.255

line vty 0 4
access-class STND-2 in
password cisco
login
```

---

### 🔹 Verification Commands

```bash
show access-lists
show running-config
show ip interface brief
```

---

## ⚠️ **Issue Encountered**

During the lab, some ACL configurations were marked incorrect in Packet Tracer even though the logic appeared correct. Additionally, connectivity tests initially showed errors such as *“destination host unreachable,”* which caused confusion.

---

## 🛠️ **Troubleshooting Steps and Commands**

To resolve the issues, the following steps were taken:

* Rebuilt ACLs from scratch to remove incorrect or extra entries:

```bash
no ip access-list standard STND-2
ip access-list standard STND-2
permit 10.2.2.0 0.0.0.3
permit 192.168.30.0 0.0.0.255
```

* Verified correct ACL placement and direction on interfaces:

```bash
interface serial 0/0/0
ip access-group STND-1 in
```

* Corrected VTY configuration by using the proper command:

```bash
line vty 0 4
access-class STND-2 in
```

* Used verification commands to confirm configuration accuracy:

```bash
show access-lists
show running-config
```

* Tested connectivity between devices to confirm expected behavior:

  * Blocked traffic from restricted networks
  * Allowed traffic for permitted networks

---

## 🧠 **Summary**

This lab demonstrated how to configure and apply both standard and extended ACLs to control network traffic. It reinforced key concepts such as ACL placement, rule order, and proper command usage. Troubleshooting emphasized the importance of verifying configurations and understanding expected network behavior when ACLs are applied.

---

## ✅ **Final Result**

All configurations were completed successfully, and the Packet Tracer activity showed:

**Score: 10/10 (Full Completion)**
