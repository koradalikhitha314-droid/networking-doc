# Lab 13 - DTP and VTP

 // ![Lab 13 Topology](lab-13-topology.png)

## Step 1 - Configure the switch-to-switch ports as trunk ports

First, I configured the ports that connect the switches to each other as trunk ports. These are the links between SW1-SW2 and SW2-SW3.

I manually configured the ports using `switchport mode trunk`. After that, I disabled DTP negotiation on these manually configured trunk ports using `switchport nonegotiate`.

To verify the configuration, I used:

`do show interfaces g0/1 switchport`

This command shows the details of the interface, including the Administrative Mode and Operational Mode.

The important difference is that the administrative mode shows how the port is configured, while the operational mode shows what the port is actually operating as.

So the idea here is:

switchport mode trunk → manually configure the port as trunk

switchport nonegotiate → stop DTP negotiation on that port

Then I checked the interface details to confirm that the port was operating as a trunk.

## Step 2 - Configure SW1 as the VTP server

Next, I configured SW1 in VTP server mode.

I configured the VTP domain using:

`vtp domain <domain-name>`

Then I created VLAN 10, VLAN 20, and VLAN 30 on SW1.

Because SW1 is the VTP server and SW2/SW3 are receiving VTP information, I checked the VLAN database on the other switches.

The result was that VLAN 10, VLAN 20, and VLAN 30 were also created on the other switches.

This shows how VTP can be used to distribute VLAN information between switches in the same VTP domain.

## Step 3 - Configure SW2 as VTP transparent

Next, I configured SW2 in VTP transparent mode using:

`vtp mode transparent`

After that, I created VLAN 40 on SW2.

Then I checked the VLAN database on SW1 and SW3 to see whether VLAN 40 was created there.

The answer was No.

VLAN 40 exists locally on SW2, but it was not added to the VLAN database of SW1 and SW3.

So the main idea of VTP transparent mode is that the switch maintains its VLANs locally instead of synchronizing its VLAN database like a VTP client.

## Step 4 - Configure SW3 as VTP client

Next, I configured SW3 as a VTP client using:

`vtp mode client`

After that, I tried to create VLAN 50 on SW3.

The VLAN was not accepted because a VTP client does not normally allow local VLAN creation/modification. The VLAN information for a VTP client is expected to come from the VTP server.

So:

VTP Server → Can create VLANs

VTP Client → Receives VLAN information

VTP Transparent → Maintains VLANs locally

Step 5 - Configure the host ports as access ports

Finally, I configured the switchports connected to the PCs as access ports and assigned them to the correct VLAN.

For example:

`switchport mode access`
`switchport access vlan 10`

I used the appropriate VLAN number for each host port based on the topology.

The important point is that the ports connected to end devices such as PCs should be access ports, while the ports connecting switches to each other were configured as trunk ports.

I also checked whether DTP was still enabled on the host-facing switchports.

Since these ports were manually configured as access ports, I verified their configuration using the switchport information.