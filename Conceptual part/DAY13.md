# Day 13 – VLAN

When we have many devices connected to the same switch, they can be part of the same Layer 2 network. If one device sends a broadcast frame, such as an ARP request, the switch can flood that broadcast within the same broadcast domain. If there are many devices in one network, this can create unnecessary broadcast traffic.

VLAN stands for **Virtual Local Area Network**. VLANs allow us to divide one physical switch network into different logical networks. For example, we can create VLAN 10 and VLAN 20. Even though both VLANs are using the same physical switch, they are logically separated. A broadcast from VLAN 10 normally stays inside VLAN 10 and does not go to VLAN 20.

We can create VLANs on a switch using:

## Switch# configure terminal
## Switch(config)# vlan 10
## Switch(config-vlan)# name VLAN10

## Switch(config)# vlan 20
## Switch(config-vlan)# name VLAN20

After creating the VLANs, we need to assign switch ports to the required VLAN. The ports connected to end devices such as PCs are normally configured as access ports. An access port normally carries traffic for one VLAN.

For example, if PC1 is connected to FastEthernet 0/1 and we want it to belong to VLAN 10:

## Switch(config)# interface fastEthernet 0/1
## Switch(config-if)# switchport mode access
## Switch(config-if)# switchport access vlan 10

Here, switchport mode access makes the port an access port, and switchport access vlan 10 assigns that port to VLAN 10.

Similarly, another port can be assigned to VLAN 20:

# Switch(config)# interface fastEthernet 0/2
# Switch(config-if)# switchport mode access
# Switch(config-if)# switchport access vlan 20

So the idea is:

PC1 → Access Port → VLAN 10

PC2 → Access Port → VLAN 20

Now, if a PC in VLAN 10 wants to communicate with a PC in VLAN 20, the switch cannot simply switch that traffic between the two VLANs because they are separate Layer 2 broadcast domains. Communication between different VLANs requires Layer 3 routing.

So:

Same VLAN → Layer 2 switching

Different VLANs → Layer 3 routing

One way to perform this routing is by using a router connected to the switch.

To carry multiple VLANs between the switch and router using one physical link, we use a trunk port. An access port normally carries traffic for one VLAN, while a trunk can carry traffic from multiple VLANs.

For example:

# Switch(config)# interface gigabitEthernet 0/1
# Switch(config-if)# switchport mode trunk

The same idea can be used when connecting two switches. For example, if SW1 and SW2 are in two different buildings and both switches have VLAN 10 and VLAN 20, the link between them can be configured as a trunk. This allows traffic from the required VLANs to travel between the switches through the same physical link.

Now the question is: if VLAN 10 and VLAN 20 are using the same trunk link, how does the receiving switch know which VLAN a frame belongs to?

This is where IEEE 802.1Q tagging is used.

When a frame travels through an 802.1Q trunk, VLAN information can be added to the Ethernet frame. We can think of this as a small label attached to the frame. The receiving switch can use that information to know which VLAN the frame belongs to.

On Cisco devices that support manual trunk encapsulation configuration, we can configure 802.1Q using:

# Switch(config)# interface gigabitEthernet 0/1
# Switch(config-if)# switchport trunk encapsulation dot1q
# Switch(config-if)# switchport mode trunk

The command switchport trunk encapsulation dot1q tells the switch to use IEEE 802.1Q for the trunk.

On some newer Cisco switches and Packet Tracer models, 802.1Q is already the available/default trunk encapsulation, so the switchport trunk encapsulation dot1q command may not be available. In that case, switchport mode trunk is enough.

For example:

VLAN 10 frame → 802.1Q tag → Trunk → Receiving switch → VLAN 10

VLAN 20 frame → 802.1Q tag → Trunk → Receiving switch → VLAN 20

There is also something called the native VLAN. Normally, VLAN traffic crossing an 802.1Q trunk is tagged, but traffic belonging to the native VLAN is normally sent without an 802.1Q tag.

We can configure the native VLAN on a trunk using:

# Switch(config-if)# switchport trunk native vlan 10

The native VLAN should normally be configured consistently on both ends of the trunk.

Now coming back to communication between different VLANs, one method we can use is Router-on-a-Stick.

Instead of using a separate physical router interface for every VLAN, we can use one physical router interface and divide it logically into multiple subinterfaces.

Suppose the physical router interface connected to the switch is G0/0. We can create:

G0/0.10 → VLAN 10
G0/0.20 → VLAN 20

For VLAN 10:

# Router(config)# interface gigabitEthernet 0/0.10
# Router(config-subif)# encapsulation dot1q 10
# Router(config-subif)# ip address <IP-address> <subnet-mask>

For VLAN 20:

# Router(config)# interface gigabitEthernet 0/0.20
# Router(config-subif)# encapsulation dot1q 20
# Router(config-subif)# ip address <IP-address> <subnet-mask>

Here, G0/0.10 and G0/0.20 are logical subinterfaces of the same physical G0/0 interface.

The command:

# encapsulation dot1q 10

tells the router that the subinterface is associated with VLAN 10.

Similarly:

# encapsulation dot1q 20

associates the other subinterface with VLAN 20.

The IP address configured on each router subinterface can act as the default gateway for the devices in that VLAN.

For example:

VLAN 10 → Router subinterface → Gateway for VLAN 10

VLAN 20 → Router subinterface → Gateway for VLAN 20

If PC1 in VLAN 10 wants to communicate with PC3 in VLAN 20, the traffic can flow like this:

PC1 → Access Port → VLAN 10 → Switch → Trunk → Router VLAN 10 subinterface → Layer 3 routing → Router VLAN 20 subinterface → Trunk → Switch → VLAN 20 → Access Port → PC3

The switch handles the Layer 2 switching, while the router performs the Layer 3 routing between VLAN 10 and VLAN 20.

The important point about Router-on-a-Stick is that one physical router interface is divided logically into multiple subinterfaces. Each subinterface handles a particular VLAN.

For example:

G0/0
 ├── G0/0.10 → VLAN 10
 └── G0/0.20 → VLAN 20

So one physical connection can carry traffic for multiple VLANs.

# We can also perform the Layer 3 routing directly on a Layer 3 switch.

Until now, we were mainly using the switch for Layer 2 switching.

For example:

instead of internal routing using both switch and routers we can use layer 3 switch.

A Layer 3 switch can perform both:

Layer 2 switching + Layer 3 routing

So the same switch can continue doing normal switching inside VLANs and can also route traffic between different VLANs.

To enable Layer 3 routing on the switch:

# Switch(config)# ip routing

The ip routing command enables the Layer 3 routing function of the switch.

However, enabling ip routing does not mean that every physical port becomes a router interface.

The physical ports can still remain normal Layer 2 switchports.

We still create VLANs normally:

# Switch(config)# vlan 10
# Switch(config)# vlan 20

The ports connected to PCs can still be configured as access ports:

# Switch(config)# interface gigabitEthernet 0/1
# Switch(config-if)# switchport mode access
# Switch(config-if)# switchport access vlan 10

and:

# Switch(config)# interface gigabitEthernet 0/2
# Switch(config-if)# switchport mode access
# Switch(config-if)# switchport access vlan 20

So:

PC → Access Port → VLAN

This part is still Layer 2 switching.

Now we need a Layer 3 interface for each VLAN. This is where an SVI (Switched Virtual Interface) is used.

For VLAN 10:

# Switch(config)# interface vlan 10
# Switch(config-if)# ip address <IP-address> <subnet-mask>
# Switch(config-if)# no shutdown

For VLAN 20:

# Switch(config)# interface vlan 20
# Switch(config-if)# ip address <IP-address> <subnet-mask>
# Switch(config-if)# no shutdown

The IP address configured on interface vlan 10 can act as the default gateway for devices in VLAN 10.

Similarly, the IP address configured on interface vlan 20 can act as the default gateway for devices in VLAN 20.

For example:

VLAN 10 → SVI VLAN 10 → 192.168.10.1

VLAN 20 → SVI VLAN 20 → 192.168.20.1

Now the Layer 3 switch can route between these two VLANs.

The traffic can look like:

PC1 → Access Port → VLAN 10 → SVI VLAN 10 → Layer 3 routing inside the switch → SVI VLAN 20 → VLAN 20 → Access Port → PC2

Here we can clearly see where Layer 2 ends and Layer 3 begins.

Inside the same VLAN:

PC1 → VLAN 10 → Switch → VLAN 10 → PC2

This is Layer 2 switching.

Between different VLANs:

PC1 → VLAN 10 → SVI VLAN 10 → Layer 3 routing → SVI VLAN 20 → VLAN 20 → PC2

This is Layer 3 routing.

So the important idea is:

VLANs provide Layer 2 separation.

SVIs provide Layer 3 interfaces/gateways for the VLANs.

ip routing allows the Layer 3 switch to route between different networks.

There is another important feature of a Layer 3 switch.

Normally, a physical switch interface works as a Layer 2 switchport.

For example:

# Switch(config)# interface gigabitEthernet 0/3
# Switch(config-if)# switchport mode access
# Switch(config-if)# switchport access vlan 10

But on a Layer 3 switch, we can remove the Layer 2 switching function from a physical interface using:

Switch(config)# interface gigabitEthernet 0/3
Switch(config-if)# no switchport

After using no switchport, the physical interface becomes a Layer 3 routed interface.

We can then assign an IP address directly to that physical interface:

# Switch(config-if)# ip address 10.0.0.1 255.255.255.252
# Switch(config-if)# no shutdown

Now G0/3 is no longer being used as a normal access or trunk port. It is being used as a Layer 3 routed interface.

For example:

Router → Routed Port → Layer 3 Switch

This type of connection can be used when the Layer 3 switch needs to connect to another router or Layer 3 device.

This is different from an SVI.

An SVI is a logical Layer 3 interface associated with a VLAN:

# Switch(config)# interface vlan 10

A routed port is a physical switch interface converted into a Layer 3 interface:

# Switch(config)# interface gigabitEthernet 0/3
# Switch(config-if)# no switchport

So:

SVI → Layer 3 gateway for a VLAN

Routed port → Physical Layer 3 connection to another Layer 3 device

A Layer 3 switch can use both at the same time.

For example:

PCs → Access Ports → VLANs → SVIs → Inter-VLAN Routing

and:

Layer 3 Switch → Routed Port → Router

The difference between Router-on-a-Stick and Layer 3 switching is:

Router-on-a-Stick:

Switch → Trunk → Router subinterfaces → Layer 3 routing

The router performs the routing between VLANs.

Layer 3 Switch:

Switch VLANs → SVIs → ip routing → Layer 3 routing inside the switch

The Layer 3 switch itself performs the routing between VLANs.

So Router-on-a-Stick uses:

One physical router interface
→ Multiple logical subinterfaces
→ Each subinterface represents a VLAN

Layer 3 switching uses:

One Layer 3 switch
→ Multiple SVIs
→ Each SVI represents a VLAN
→ ip routing performs the routing

And if the Layer 3 switch needs a physical Layer 3 connection to another device, we can use:

# interface g0/3
# no switchport
# ip address <IP-address> <subnet-mask>
# no shutdown

One important thing I understood is that a trunk port itself does not perform routing.

A trunk only carries Layer 2 traffic from multiple VLANs.

The actual routing between different VLANs is performed by a Layer 3 device such as a router or Layer 3 switch.

Also, VLANs do not mean that every frame is broadcast. Normal unicast frames are forwarded by the switch using its MAC address table. Broadcast frames, such as ARP requests, are flooded within the same VLAN.

In a real network, VLANs can be used to separate different groups of devices logically. For example, different departments or types of devices can be placed into different VLANs. This separates their broadcast domains and allows administrators to control how traffic is routed between those VLANs.

