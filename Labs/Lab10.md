## VLAN PART-1

![alt text](Lab10-1.png)

![alt text](Lab10.1.png)

In this lab, we configured three different VLANs on a switch and connected the switch to a router.

The three VLANs were:

VLAN 10 → Engineering → 10.0.0.0/26

VLAN 20 → HR → 10.0.0.64/26

VLAN 30 → Sales → 10.0.0.128/26

The main goal of this lab was to create the VLANs, assign the correct switch ports to those VLANs, configure the router interfaces as the gateways, and then test connectivity between the PCs.

First, I calculated the network address, broadcast address, first usable address, and last usable address for each subnet.

For VLAN 10:

Network address → 10.0.0.0
Broadcast address → 10.0.0.63
First usable → 10.0.0.1
Last usable → 10.0.0.62

The PCs were:

PC1 → 10.0.0.1
PC2 → 10.0.0.2

The gateway was configured as the last usable address:

Gateway → 10.0.0.62

For VLAN 20:

Network address → 10.0.0.64
Broadcast address → 10.0.0.127
First usable → 10.0.0.65
Last usable → 10.0.0.126

The PCs were:

PC3 → 10.0.0.65
PC4 → 10.0.0.66

The gateway was:

Gateway → 10.0.0.126

For VLAN 30:

Network address → 10.0.0.128
Broadcast address → 10.0.0.191
First usable → 10.0.0.129
Last usable → 10.0.0.190

The PCs were:

PC5 → 10.0.0.129
PC6 → 10.0.0.130

The gateway was:

Gateway → 10.0.0.190

All three networks use a /26 subnet mask:

255.255.255.192

So the basic addressing was:

VLAN 10 → 10.0.0.0/26 → Gateway 10.0.0.62
VLAN 20 → 10.0.0.64/26 → Gateway 10.0.0.126
VLAN 30 → 10.0.0.128/26 → Gateway 10.0.0.190

After calculating the addresses, I configured the IP address, subnet mask, and default gateway on each PC using Packet Tracer's PC configuration.

For example:

PC1:
IP address → 10.0.0.1
Subnet mask → 255.255.255.192
Gateway → 10.0.0.62

PC2:
IP address → 10.0.0.2
Subnet mask → 255.255.255.192
Gateway → 10.0.0.62

PC3:
IP address → 10.0.0.65
Subnet mask → 255.255.255.192
Gateway → 10.0.0.126

PC4:
IP address → 10.0.0.66
Subnet mask → 255.255.255.192
Gateway → 10.0.0.126

PC5:
IP address → 10.0.0.129
Subnet mask → 255.255.255.192
Gateway → 10.0.0.190

PC6:
IP address → 10.0.0.130
Subnet mask → 255.255.255.192
Gateway → 10.0.0.190

Next, I connected the switch and router using straight-through Ethernet cables.

There were three separate connections between the router and the switch because this lab uses a separate physical router interface for each VLAN.

The idea is:

VLAN 10 → Switch → Router interface → Gateway 10.0.0.62

VLAN 20 → Switch → Router interface → Gateway 10.0.0.126

VLAN 30 → Switch → Router interface → Gateway 10.0.0.190

On the router, I configured an IP address on each interface. These IP addresses are the gateway addresses that were assigned to the PCs.

For example:

Router# configure terminal

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 10.0.0.62 255.255.255.192
Router(config-if)# no shutdown

Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 10.0.0.126 255.255.255.192
Router(config-if)# no shutdown

Router(config)# interface gigabitEthernet 0/2
Router(config-if)# ip address 10.0.0.190 255.255.255.192
Router(config-if)# no shutdown

The exact router interface numbers depend on the topology, but the important idea is that each physical router interface belongs to a different IP network.

So:

Router G0/0 → 10.0.0.62 → VLAN 10 gateway

Router G0/1 → 10.0.0.126 → VLAN 20 gateway

Router G0/2 → 10.0.0.190 → VLAN 30 gateway

The ip address command assigns the Layer 3 address to the router interface.

The no shutdown command enables the interface.

Next, I configured the VLANs on the switch.

First, I created the VLANs and gave them meaningful names:

Switch# configure terminal

Switch(config)# vlan 10
Switch(config-vlan)# name Engineering

Switch(config)# vlan 20
Switch(config-vlan)# name HR

Switch(config)# vlan 30
Switch(config-vlan)# name Sales

Now the switch has three separate VLANs:

VLAN 10 → Engineering

VLAN 20 → HR

VLAN 30 → Sales

After creating the VLANs, I assigned the PC-facing switch interfaces to the correct VLAN.

For VLAN 10, the ports connected to PC1 and PC2 were configured as access ports:

Switch(config)# interface range fastEthernet 3/1 - 4/1
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10

This means the selected ports belong to VLAN 10.

So:

PC1 → Access Port → VLAN 10

PC2 → Access Port → VLAN 10

For VLAN 20, the ports connected to PC3 and PC4 were assigned to VLAN 20:

Switch(config)# interface range fastEthernet 5/1 - 6/1
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20

So:

PC3 → Access Port → VLAN 20

PC4 → Access Port → VLAN 20

For VLAN 30, the ports connected to PC5 and PC6 were assigned to VLAN 30:

Switch(config)# interface range fastEthernet 7/1 - 8/1
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30

So:

PC5 → Access Port → VLAN 30

PC6 → Access Port → VLAN 30

The important thing here is that the switch ports connected to the PCs are access ports, and each access port is assigned to one VLAN.

The router-facing switch ports were also placed into their respective VLANs so that each physical router connection belongs to the correct VLAN.

The overall idea is:

PC1/PC2 → VLAN 10 → Switch → Router interface for VLAN 10

PC3/PC4 → VLAN 20 → Switch → Router interface for VLAN 20

PC5/PC6 → VLAN 30 → Switch → Router interface for VLAN 30

This lab is different from Router-on-a-Stick.

In Router-on-a-Stick, we use:

One physical router interface → Multiple subinterfaces → Multiple VLANs

But in this lab, we used:

VLAN 10 → One physical router interface

VLAN 20 → Another physical router interface

VLAN 30 → Another physical router interface

So each VLAN has its own physical router connection.

Once the configuration was completed, I used the PC command prompt to test connectivity using ping.

For example:

PC1> ping 10.0.0.2

PC1 and PC2 are in the same VLAN and same subnet, so their traffic can be handled by Layer 2 switching.

The flow is:

PC1 → VLAN 10 → Switch → VLAN 10 → PC2

Then I tested communication between PCs in different VLANs.

For example:

PC1> ping 10.0.0.65

Here PC1 is in VLAN 10 and PC3 is in VLAN 20.

Because they are in different VLANs and different IP networks, the traffic needs Layer 3 routing.

The flow is:

PC1 → VLAN 10 → Switch → VLAN 10 router interface → Layer 3 routing → VLAN 20 router interface → Switch → VLAN 20 → PC3

Similarly, communication between VLAN 10 and VLAN 30 uses the router:

PC1 → VLAN 10 → Router → Routing → VLAN 30 → PC5

And communication between VLAN 20 and VLAN 30:

PC3 → VLAN 20 → Router → Routing → VLAN 30 → PC5

I also used Packet Tracer's Simulation Mode to observe the packets while testing connectivity.

When a PC communicates with another PC in the same subnet, the switch handles the Layer 2 forwarding using MAC addresses.

When a PC communicates with a device in another subnet, the PC sends the traffic to its default gateway. The router then performs the Layer 3 routing and forwards the packet toward the destination network.

For example:

PC1 → Default Gateway 10.0.0.62 → Router → Destination Network 10.0.0.64/26 → PC3

This lab helped me understand how VLANs, access ports, IP addressing, default gateways, switches, and routers work together.

The main commands I used were:

Router# configure terminal

Router(config)# interface <interface>
Router(config-if)# ip address <IP-address> <subnet-mask>
Router(config-if)# no shutdown

For VLAN creation:

Switch# configure terminal

Switch(config)# vlan 10
Switch(config-vlan)# name Engineering

Switch(config)# vlan 20
Switch(config-vlan)# name HR

Switch(config)# vlan 30
Switch(config-vlan)# name Sales

For assigning access ports:

Switch(config)# interface range <interfaces>
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan <VLAN-number>

For connectivity testing:

PC> ping <destination-IP>

The main thing I understood from this lab is that VLANs divide the switch into separate Layer 2 broadcast domains. Access ports connect end devices to their assigned VLAN. Each VLAN in this particular lab has its own IP network and its own physical router interface acting as the default gateway. Devices in the same VLAN can communicate using Layer 2 switching, while communication between different VLANs requires the router to perform Layer 3 routing.

