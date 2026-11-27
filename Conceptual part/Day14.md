## DTP and VTP

# DTP

DTP stands for Dynamic Trunking Protocol.

DTP is a Cisco proprietary protocol used to dynamically negotiate whether a link between two Cisco switches should operate as a trunk.

Normally, we can manually configure a switch port as:

<Switchport mode access>

or:

<switchport mode trunk>

With DTP, the switches can negotiate the trunking state between themselves.

The important point is that DTP is mainly about trunk negotiation.

It does not create VLANs or synchronize the VLAN database. That is what VTP is related to.

DTP has different switchport modes.

The important ones are:

*access*
*trunk*
*dynamic auto*
*dynamic desirable*

<switchport mode access>

When we configure:

<Switch(config)# interface g0/1>
<Switch(config-if)# switchport mode access>

the interface is forced to operate as an access port.

It does not negotiate to become a trunk.

So:

SW1 access ↔ SW2 access

results in an access link.

switchport mode trunk

When we configure:

<Switch(config)# interface g0/1>
<Switch(config-if)# switchport mode trunk>

the interface is forced to operate as a trunk.

So the link can carry multiple VLANs.

So:

SW1 trunk ↔ SW2 trunk

results in a trunk link.

switchport mode dynamic auto

When we configure:

<Switch(config)# interface g0/1>
<Switch(config-if)# switchport mode dynamic auto>

the port is passive.

It does not actively try to form a trunk.

It will become a trunk if the other side is willing to form a trunk.

For example:

SW1 dynamic auto ↔ SW2 dynamic desirable

The desirable side actively tries to form a trunk, and the auto side accepts the negotiation.

Result:

# TRUNK

But if both sides are dynamic auto:

SW1 dynamic auto ↔ SW2 dynamic auto

neither side actively tries to form a trunk.

Result:

# ACCESS

So dynamic auto can be remembered as:

"I won't actively ask for a trunk, but I'll accept one if the other side wants it."

switchport mode dynamic desirable

When we configure:

<Switch(config)# interface g0/1>
<Switch(config-if)# switchport mode dynamic desirable>

the port is active in trying to form a trunk.

It sends DTP negotiation messages and tries to make the link a trunk.

For example:

SW1 dynamic desirable ↔ SW2 dynamic auto

Result:

# TRUNK

Because desirable actively tries to form the trunk and auto accepts it.

If both sides are desirable:

SW1 dynamic desirable ↔ SW2 dynamic desirable

Result:

# TRUNK

Both sides are willing to negotiate a trunk.

The important DTP combinations are:

dynamic auto + dynamic auto       → ACCESS

dynamic auto + dynamic desirable  → TRUNK

dynamic desirable + dynamic auto  → TRUNK

dynamic desirable + desirable     → TRUNK

trunk + dynamic auto              → TRUNK

trunk + dynamic desirable         → TRUNK

access + dynamic auto             → ACCESS

access + dynamic desirable        → ACCESS

So the easiest way to remember the two dynamic modes is:

dynamic auto       → passive
dynamic desirable  → actively tries to form a trunk

One important point is that using DTP is not always preferred in real networks. For more predictable and secure configurations, trunk and access modes can be configured explicitly instead of relying on negotiation.

DTP can also be disabled on an interface using:

<Switch(config-if)# switchport nonegotiate>

This is generally used when the port is manually configured and we do not want DTP negotiation.

So the main idea of DTP is:

SW1 → DTP negotiation → SW2
             ↓
     Decide trunk/access

DTP is about deciding the port/link mode.

## VTP

VTP stands for VLAN Trunking Protocol.

VTP is another Cisco proprietary protocol, but unlike DTP, its main purpose is related to VLAN database management and synchronization.

Imagine a company has many Cisco switches:

SW1 ↔ SW2 ↔ SW3 ↔ SW4

Suppose VLAN 10, VLAN 20, and VLAN 30 need to exist on all of these switches.

Without VTP, we would normally create and modify the VLANs separately on each switch.

VTP can be used to distribute VLAN information between switches in the same VTP domain.
For example:

VLAN created/modified on VTP Server ->  VTP advertisemts -> VTP Client switches->  VLAN database updated

So the main idea is:

DTP → negotiates trunking

VTP → distributes/synchronizes VLAN information

VTP works using VTP advertisements sent between switches.

There are three traditional VTP modes that are important for this topic:

*Server*
*Client*
*Transparent*

# VTP Server

In traditional VTP operation, the VTP server is the switch where we can create, modify, and delete VLANs.

For example:


<Switch(config)# vtp mode server>

Then we can create a VLAN:

<Switch(config)# vlan 10>
<Switch(config-vlan)# name Engineering>

The VLAN information can then be advertised to other VTP switches in the same VTP domain.

A VTP server therefore acts as a central place for VLAN configuration in a traditional VTP setup.

VTP server is also the default VTP mode on many Cisco switches.

# VTP Client

A VTP client receives VLAN information from VTP servers.

For example:

<Switch(config)# vtp mode client>

A VTP client normally cannot create, modify, or delete VLANs locally in the normal traditional VTP model.

Instead, it learns VLAN information from VTP advertisements.

The basic idea is:

VTP Server
    ↓
VTP advertisement
    ↓
VTP Client
    ↓
VLAN database updated

This can be useful when many switches need the same VLAN information.

# VTP Transparent

The third mode is VTP transparent.

We can configure it using:

<Switch(config)# vtp mode transparent>

A switch in transparent mode does not participate in VTP database synchronization in the same way as a VTP server or client.

It maintains its own local VLAN configuration instead of learning its VLAN database from a VTP server.

This means we can create and modify VLANs locally on the transparent switch.

For example:

<Switch(config)# vtp mode transparent>

<Switch(config)# vlan 10>
<Switch(config-vlan)# name Engineering>

The important correction here is that VTP transparent does not simply mean that it never sends or forwards VTP advertisements.

In traditional VTP versions such as VTP v1/v2, a transparent switch does not synchronize its own VLAN database with the VTP domain, but it can forward VTP advertisements received from other switches.

So:

VTP Server → VTP advertisement → Transparent switch → other switch

The transparent switch forwards the advertisement, but it does not use that advertisement to automatically synchronize its own VLAN database.

This is an important difference.

# VTP Domain

VTP switches normally need to belong to the same VTP domain to participate in the same VTP management domain.

We can configure a domain name using:

Switch(config)# vtp domain <domain-name>

For example:

Switch(config)# vtp domain COMPANY

The switches participating in the same VTP domain should use the appropriate matching VTP domain configuration.

VTP can also use a password:

Switch(config)# vtp password <password>

This helps ensure that only switches with the correct VTP configuration participate in the intended VTP domain.

The VTP Revision Number Problem

One of the important risks associated with VTP is the VTP revision number.

Suppose a network already has many correctly configured VLANs:

VLAN 10
VLAN 20
VLAN 30
VLAN 40

Now imagine an old switch is connected to the network.

If that switch has a higher VTP revision number and belongs to the same VTP domain, it can advertise its VLAN database.

Other VTP switches may accept the information based on the VTP rules and revision number.

This can cause an unwanted VLAN database change.

To check the status we will use : show vtp status