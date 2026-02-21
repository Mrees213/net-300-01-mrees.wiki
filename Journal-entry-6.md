📘 Tech Journal — Lab 6-2 NAT PAT (Port Address Translation)
🔹 Lab Objective

Configure PAT (Port Address Translation) on Router 1 so that:

Internal network: 192.168.0.0/24

Shared public IP: 30.0.0.120

All internal clients use ONE public IP via port multiplexing

This simulates how home and enterprise edge routers allow many devices to share one IPv4 address.

🧠 Concept Review — What is PAT?

Dynamic NAT = 1 public IP per private IP

PAT (Overload) = Many private IPs share ONE public IP

Router tracks sessions using TCP/UDP port numbers

Solves IPv4 exhaustion problem

🛠️ Complete PAT Configuration (With Explanation)

All configuration is done on the NAT router (R1).

1️⃣ Configure Router Interfaces
Inside Interface (LAN side)
interface fastethernet 0/0
ip address 192.168.0.1 255.255.255.0
ip nat inside
no shutdown

Explanation:

Assigns LAN gateway IP

ip nat inside marks this as the private side

NAT only translates traffic leaving inside → outside

Outside Interface (WAN side)
interface serial 0/0/0
ip address 30.0.0.1 255.0.0.0
ip nat outside
no shutdown

Explanation:

Assigns WAN IP

ip nat outside marks this as public-facing interface

Required for NAT directionality

2️⃣ Configure Default Route
ip route 0.0.0.0 0.0.0.0 30.0.0.2

Explanation:

Sends all unknown traffic to Router 2

Without this, traffic never leaves R1

NAT will not trigger if routing fails

3️⃣ Create NAT Pool
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

Explanation:

Creates a pool named test

Only one IP in this pool

Netmask must match WAN network

Even with one IP, Cisco requires a pool definition

4️⃣ Create Access List
access-list 1 permit 192.168.0.0 0.0.0.255

Explanation:

Defines which internal IPs can be translated

Wildcard mask 0.0.0.255 = entire /24 network

NAT only translates traffic matching this ACL

If ACL is wrong → NAT will not activate.

5️⃣ Enable PAT (Overload)
ip nat inside source list 1 pool test overload

Explanation:

inside source → translate private source IPs

list 1 → match ACL 1

pool test → use public IP pool

overload → allow multiple devices to share one IP using ports

This is the command that makes PAT work.

🔍 Verification Commands
Check NAT Table
show ip nat translations

Shows active translations like:

Inside local     Inside global
192.168.0.5      30.0.0.120:1025

Port numbers differentiate sessions.

Check NAT Statistics
show ip nat statistics

Look for:

Total active translations

Hits

Misses

Inside/Outside interfaces

Verify NAT Configuration
show running-config | section nat

Should display:

ip nat inside
ip nat outside
ip nat pool test ...
ip nat inside source list 1 pool test overload
🔎 Troubleshooting Checklist

If NAT table is empty:

Generate traffic (ping or HTTP)

Verify default route exists

Confirm ip nat inside is on LAN interface

Confirm ip nat outside is on WAN interface

Confirm ACL exists and matches subnet

Check routing to external server

🧪 Clearing NAT Table
clear ip nat translation *

Useful when testing repeatedly.

🎯 Key Takeaways

PAT allows thousands of clients to share one IP.

NAT only triggers when routing works.

ACL defines which traffic gets translated.

Inside/Outside designation is critical.

Verification commands must be run in privileged mode (Router#).

🏁 Real-World Application

PAT is used in:

Home routers

Enterprise edge firewalls

ISP customer gateways

Cloud NAT gateways

Without PAT, IPv4 would have collapsed long ago.