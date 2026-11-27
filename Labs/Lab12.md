# Day 12 Lab - VLANs Part 3 Multi Layer Switch

![alt text](Lab12.png)

![alt text](Lab12.1.png)

In this lab, SW2 was replaced with a multilayer switch.

The devices were already pre-configured from the previous lab.

SW1-SW2 are connected through a trunk, and R1-SW2 was using Router-on-a-Stick (ROAS).

The main task was to remove ROAS and make SW2 perform inter-VLAN routing using SVIs.

## Step 1 - Replace ROAS with a Layer 3 Point-to-Point Connection

First, I checked the existing configuration on R1:

<R1# do show running-config>

I saw that R1 was using ROAS with subinterfaces:

G0/0.10
G0/0.20
G0/0.30

So I removed the ROAS subinterfaces:

<R1(config)# no interface g0/0.10>
<R1(config)# no interface g0/0.20>
<R1(config)# no interface g0/0.30>

Then I configured the physical G0/0 interface with the IP address given in the topology:

<R1(config)# interface g0/0>
<R1(config-if)# ip address 10.0.0.194 255.255.255.252>
<R1(config-if)# no shutdown>

I checked the interface using:

<R1>(config-if)# do show ip interface brief>

I also checked the running configuration:

<R1(config-if)# do show running-config>

Now the connection between R1 and SW2 is a Layer 3 point-to-point connection.

R1 10.0.0.194
      ↕
SW2 10.0.0.193

On SW2, I configured a default route using R1 as the next hop:

<SW2(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.194>

This means traffic for unknown networks will be sent to R1.

# Step 2 - Configure SVIs on SW2

The VLANs were already created on SW2 from the previous lab.

The port connected to R1 was previously configured as a trunk because of ROAS.

First, I reset that interface:

<SW2(config)# default interface g1/0/2>

Then I entered the interface:

<SW2(config)# interface g1/0/2>

I converted it from a Layer 2 switchport to a Layer 3 routed port:

<SW2(config-if)# no switchport>

Then I assigned the IP address:

<SW2(config-if)# ip address 10.0.0.193 255.255.255.252>
<SW2(config-if)# no shutdown>

Now the R1-SW2 connection is a Layer 3 connection instead of a trunk.

Next, I created SVIs for the VLANs.

For VLAN 10:

<SW2(config)# interface vlan 10>
<SW2(config-if)# ip address 10.0.0.62 255.255.255.192>
<SW2(config-if)# no shutdown>

For VLAN 20:

<SW2(config)# interface vlan 20>
<SW2(config-if)# ip address 10.0.0.126 255.255.255.192>
<SW2(config-if)# no shutdown>

For VLAN 30:

<SW2(config)# interface vlan 30>
<SW2(config-if)# ip address 10.0.0.190 255.255.255.192>
<SW2(config-if)# no shutdown>

These SVI IP addresses are used as the default gateways for their VLANs.

Then I enabled Layer 3 routing on SW2:

SW2(config)# ip routing

I checked the IP addresses using:

<SW2# show ip interface brief>

This confirmed the SVI and routed-interface IP addresses.

# Step 3 - Test Inter-VLAN Connectivity

![alt text](Lab12.2.png)

I tested connectivity between different VLANs using `ping`.

First, I tested:

C:\> ping 10.0.0.129

The first request timed out, but the next three requests received replies.

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

Then I tested:

C:\> ping 10.0.0.65

Again, the first request timed out, but the next three requests received replies.

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

This shows that communication between the different VLANs is working.

Step 4 - Test Internet Connectivity

Finally, I tested Internet connectivity by pinging:

C:\> ping 1.1.1.1

This time, all four requests received replies:

Reply from 1.1.1.1: bytes=32 time<1ms TTL=253
Reply from 1.1.1.1: bytes=32 time<1ms TTL=253
Reply from 1.1.1.1: bytes=32 time<1ms TTL=253
Reply from 1.1.1.1: bytes=32 time<1ms TTL=253

The result was:

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)