# Day 7 –  Network Device Configuration Lab

![alt text](Lab7.png)

In this lab, I worked with a router, two switches, and four PCs. First, I configured the hostnames of the network devices so that they could be easily identified. I changed the router hostname to `R1` and the switch hostnames to `SW1` and `SW2`.

After that, I assigned the required IP addresses to the router and PCs according to the network shown in the topology. This allowed the devices to communicate with each other using IP addresses.

Next, I manually configured the speed and duplex settings on the interfaces connected to other networking devices. Speed determines how fast data can be transmitted through the interface, while duplex determines how communication takes place. In full-duplex communication, devices can send and receive data at the same time.

I also added descriptions to the interfaces. These descriptions help us understand what each interface is connected to and make the configuration easier to manage in a real network.

Finally, I checked the interfaces and disabled the interfaces that were not connected to any device. For this, I used the `shutdown` command on the unused interfaces. The `no shutdown` command is used when we want to enable an interface again.

This lab helped me understand some basic configuration tasks that a network administrator performs on real network devices, such as giving devices meaningful names, assigning IP addresses, configuring interface speed and duplex, documenting interfaces with descriptions, and disabling unused ports for better network management and security.