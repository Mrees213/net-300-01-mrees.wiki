OSPF Configuration Summary

In this lab, I configured OSPF across four routers to allow dynamic routing between multiple networks. After assigning IP addresses to all router interfaces and end devices based on the given addressing table, I enabled OSPF using process ID 1 on each router.

Each router was configured to advertise its directly connected networks using the network command with the appropriate wildcard masks. All networks were placed into Area 0 to maintain a single OSPF backbone area.

Once OSPF was enabled, the routers formed neighbor adjacencies and exchanged routing information. This allowed routes to be dynamically learned rather than manually configured.

To verify functionality, I tested connectivity by pinging from the East PC to the West PC, which was successful. I also used the show ip route command to confirm that OSPF routes were present and correctly learned on each router.

This lab demonstrated how OSPF simplifies routing by automatically sharing network information between routers.