# Lab 5 – Ethernet LAN Switching Lab

![alt text](Lab5.png)

In this lab, I worked with two switches and four PCs, where all the PCs were in the `192.168.1.0/24` network. Initially, both switches had empty MAC address tables, and all the PCs had empty ARP tables.

Before sending the ping, I first analyzed what would happen when PC1 tries to ping PC3. PC1 knows the IP address of PC3, but it does not know the MAC address of PC3. So, before sending the actual ICMP packet, PC1 sends an ARP request to find the MAC address associated with PC3's IP address. The ARP request is a broadcast, so the switch forwards it through the LAN. PC3 receives the request and sends an ARP reply containing its MAC address. After PC1 learns the MAC address of PC3, it can send the actual ICMP Echo Request. PC3 then sends an ICMP Echo Reply back to PC1. So, ARP is used to find the MAC address, while ICMP ping is used to test connectivity between the devices.

After making this analysis, I used Packet Tracer's Simulation Mode and pinged PC1 to PC3. I observed the ARP request, ARP reply, and then the ICMP packets moving through the network. This helped me verify whether my understanding of the communication process was correct.

Next, I generated more traffic by pinging PC4 to PC2. The purpose was to allow the switches to learn the MAC addresses of the PCs. When a frame enters a switch, the switch looks at the source MAC address and learns which port that MAC address is connected to. These addresses are added dynamically to the switch's MAC address table.

After generating the traffic, I entered privileged EXEC mode and used the command:

`show mac address-table`

This allowed me to see the MAC addresses that the switch had learned and the interfaces associated with them. I performed the same process on the second switch and checked its MAC address table as well.

Finally, I cleared the dynamically learned MAC addresses from the switches using:

`clear mac address-table dynamic`

This removed the dynamically learned MAC address entries, allowing the switches to learn them again when new traffic was generated.

(Lab5.1.png)

This lab helped me understand what actually happens inside a real LAN. When one device wants to communicate with another device, ARP can be used to find the destination MAC address from its IPv4 address. The device then sends an Ethernet frame, and the switch uses its MAC address table to decide where the frame should be forwarded. If the switch does not yet know the destination MAC address, it can flood the frame through the appropriate ports. As devices communicate, the switch learns their source MAC addresses and builds its MAC address table dynamically. This is how ARP, Ethernet frames, MAC addresses, and Layer 2 switches work together during communication in a LAN.