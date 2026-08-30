## CIDR

CIDR (Classless Inter-Domain Routing) was introduced to remove the restrictions of the old IP address classes.

Previously, IP addresses were divided into classes such as Class A, B, and C, with fixed default network sizes.

For example, a Class C network traditionally uses:/24

which provides:

2^8= 256 total addresses
254 usable host addresses

If a network only needs a few devices, many addresses would be unused. CIDR allows different prefix lengths, instead of being restricted to the classful defaults.

CIDR Notation

Previously, subnet masks were commonly represented using dotted-decimal notation:

255.255.255.0

CIDR represents the same mask using slash notation:

/24

Therefore:

255.255.255.0 = /24

The /24 means 24 bits are used for the network portion and the remaining 8 bits are for hosts.