# Day 6 – IPv4 Addressing Lab

![alt text](Lab6.png)

In this lab, I worked with a router, switches, and PCs in Cisco Packet Tracer. The main purpose of this lab was to configure IP addresses on the router interfaces and PCs, verify the configuration, save it, and test connectivity.

First, I configured the hostname of the router. Initially, the router had its default name, so I entered privileged EXEC mode and then global configuration mode and changed the hostname to `R1`.

R1> enable
R1# configure terminal
R1(config)# hostname R1

After configuring the hostname, I used the show ip interface brief command to check the router's interfaces. This command gives a quick view of the available interfaces, their IP addresses, and their status and protocol.

R1# show ip interface brief

At this point, the required IP addresses were not configured on the router interfaces. So, I entered the interfaces that were being used in the topology and assigned their IP addresses and subnet masks. After entering the interface configuration mode, I used the ip address command and then no shutdown to enable the interface.

The basic process was:

R1# configure terminal
R1(config)# interface <interface-name>
R1(config-if)# ip address <IP-address> <subnet-mask>
R1(config-if)# no shutdown

I repeated this process for the router interfaces that were being used in the topology.

After configuring the interfaces, I used do show ip interface brief to check them again. The do command is useful because I was still inside configuration mode, but I wanted to run the show command without exiting configuration mode.

R1(config-if)# do show ip interface brief

This allowed me to verify whether the IP addresses were correctly assigned and whether the interfaces were working.

Next, I used the show running-config command to check whether the changes I made were present in the current running configuration.

R1# show running-config

While checking this command in Packet Tracer, I initially saw only the hostname and thought that the remaining configuration was missing. However, show running-config can contain a lot of output and it is displayed page by page. When --More-- appears, I can press the Spacebar to continue and see the remaining configuration, including the interface IP addresses.

After verifying the running configuration, I saved the configuration so that the changes would not be lost after restarting the router. I used:

R1# write memory

This saves the current running configuration into the startup configuration.

Finally, I configured the IP addresses of PC1, PC2, and PC3 using the PC configuration options available in Cisco Packet Tracer. After configuring the router interfaces and the PCs, I used ping between the PCs to test whether they were able to communicate successfully.