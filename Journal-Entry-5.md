Lab 6-1: Static NAT (Packet Tracer)

Goal: Publish an internal server 10.0.0.2 as a public IP 50.0.0.1 so outside hosts (ex: 30.0.0.2) can reach it.

1) Set NAT inside/outside interfaces (R1)

Inside = interface facing the private LAN (10.0.0.0/8)

Outside = interface facing the WAN/ISP side (20.0.0.0/8)

R1(config)#interface fa0/0
R1(config-if)#ip nat inside

R1(config)#interface s0/0/0
R1(config-if)#ip nat outside
2) Create static NAT mapping

Maps the inside-local (private server) to inside-global (public IP):

R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
3) Verification commands
show ip nat translations
show ip nat statistics
Notes / Troubleshooting

If outside PC can’t reach 50.0.0.1, confirm routing:

R1 has route to 30.0.0.0/8 via 20.0.0.1

R0 has route to 50.0.0.0/8 via 20.0.0.2

Ensure interfaces are up (no shutdown) and serial link is up (clock rate set on DCE side).