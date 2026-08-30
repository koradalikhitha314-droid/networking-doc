## Day7-ipv4 header
 
When a device wants to send data to another device using IPv4, the data is placed inside an IPv4 packet.

The packet contains an IPv4 header followed by the actual data (payload).

![alt text](ipv4header.png)

The IPv4 header contains information that helps the network understand things like:

* Which version of IP is being used
* How long the IPv4 header is
* How the traffic should be treated
* Whether there is network congestion
* How large the complete packet is
* Where the packet came from
* Where the packet needs to go
* How the packet should be handled while travelling through the network.

# IPv4 Header Size

The IPv4 header normally starts at 20 bytes.

It can become larger because of the Options field.

Minimum header = 20 bytes
Maximum header = 60 bytes

So:20 bytes → normal header
   20–60 bytes → depending on whether Options are present

The Options field is optional and can add up to 40 extra bytes.

# 1.version

The first field is Version, which is 4 bits.It tells the receiver which version of IP is being used.(may be version 4 or 6)

For an IPv4 packet:Version = 4

So the receiver knows:

"This is an IPv4 packet, so I should interpret the rest of the header according to IPv4 rules."

# 2. IHL — Internet Header Length

IHL is 4 bits.The IPv4 header is not always the same size because the Options field can be present or absent.

Therefore, the receiver needs to know:*"How many bytes belong to the IPv4 header?"*

IHL provides this information.IHL counts the header in groups of 4 bytes.

For example:IHL = 5
            5 × 4 = 20 bytes

So an IHL value of 5 means the IPv4 header is 20 bytes long.
It tells the receiver where the IPv4 header ends and where the actual data begins.

# 3.DSCP — Differentiated Services Code Point

DSCP is a 6-bit field used for QoS (Quality of Service). It helps the network identify different types of traffic and give them different treatment.

For example, during network congestion:(like traffic jam)

Voice traffic      → Higher priority
Video traffic      → Higher priority
File download      → Lower priority

This helps delay-sensitive traffic like voice and video get better treatment when the network is busy.

DSCP helps prioritize different types of network traffic; it does not prioritize individual messages or parts of a response.

It means the packet gets better/faster treatment by the network, especially when there is congestion.

# ECN — Explicit Congestion Notification-2bits

ECN helps notify the sender when there is network congestion without necessarily dropping the packet.

simply sender -> router (congestion occurs) then the traffic will be marked by ecn and recieved to -> reciever (so this packets marked as congestion so ,I should inform to sender)->(informing)sender (so that it will reduce sending rate).

# 5.Total Length — 16 bits(2bytes)

Total Length tells us the size of the entire IPv4 packet, including both the IPv4 header and the actual data.

For example:IPv4 Header = 20 bytes
            Data        = 1000 bytes (total=1020 bytes)
# 6.Identification

Identification is a 16-bit field used when an IPv4 packet is fragmented.

If a packet is larger than the MTU (Maximum Transmission Unit) of a network link, it may need to be divided into smaller fragments.

Each fragment gets its own IPv4 header, but all fragments from the same original packet have the same Identification value. This helps the receiving host recognize which fragments belong together and reassemble the original packet.

# 7.Flags

The Flags field takes 3 bits and is mainly used to control fragmentation.

When a packet is too large for the network's MTU, it may need to be divided into smaller fragments. The Flags field helps tell the network whether the packet can be fragmented and whether more fragments are still coming

Bit 1 → Reserved → always 0 ,Bit 2 → DF (Don't Fragment) ,Bit 3 → MF (More Fragments)

DF — Don't Fragment.DF tells whether the packet is allowed to be fragmented.

DF = 0 → Fragmentation is allowed
DF = 1 → Do not fragment the packet

So if DF = 1 and the packet is too large for the MTU, the router cannot simply split it into fragments.

MF — More Fragments.MF tells the receiver whether more fragments belonging to this packet are still coming.

For example:

Fragment 1 → MF = 1
Fragment 2 → MF = 1
Fragment 3 → MF = 0  ← Last fragment

Here, the first two fragments say:"More fragments are coming."

The last fragment says:"This is the final fragment."

# 8. Fragment Offset

Fragment Offset takes 13 bits and is used when an IPv4 packet is divided into smaller fragments.

When the original packet is fragmented, the receiver needs to know **where the data from each fragment belongs in the original packet**. The Fragment Offset provides that position, so the receiver can put the fragments back together correctly.

The offset is measured in **8-byte units**, not directly in bytes.

For example:
Fragment 1 → Offset = 0
Fragment 2 → Offset = 125
Fragment 3 → Offset = 250


This means the receiver can determine the position of each fragment's data in the original packet.

 **Fragment Offset tells the receiver where each fragment belongs in the original packet.**

# 9.TTL — Time To Live

TTL takes **8 bits** and is used to prevent an IPv4 packet from travelling around the network forever.

The sender puts an initial TTL value in the packet. Every time the packet passes through a **router (hop)**, the TTL is reduced by at least 1.

For example:
Sender → Router 1 → Router 2 → Destination
 TTL 64     63         62          61

If the TTL reaches **0**, the packet is discarded instead of being forwarded further. This is useful for preventing packets from continuously travelling through the network because of routing loops.

The packet **does not need to reach TTL 0 to reach the destination**. It can arrive with any positive TTL value.

Also, if the destination sends a reply, that reply is a **new IP packet with its own TTL value**.

TTL limits how many network hops a packet can make before it is discarded.

# 10.Protocol

The Protocol field takes 8 bits and tells the IPv4 layer which protocol should handle the data carried inside the IPv4 packet.

For example, if an application sends data using TCP, the IPv4 header will contain:

Protocol = 6

The value 6 tells the IPv4 layer:"The payload of this packet belongs to TCP."(simply the protocol belongs to layer 4 pdu .Here the ipv4 header belongs to layer 3)

Similarly:6  → TCP
          17 → UDP
          1  → ICMP
          89 → OSPF

The Protocol field is part of the Layer 3 IPv4 header, but it identifies which upper-layer protocol should handle the payload.

# 11.Header Checksum

The Header Checksum takes 16 bits and is used to detect whether the IPv4 header has been corrupted while travelling through the network.

It checks only the IPv4 header, not the actual payload.

The basic process is:

Sender
   ↓
Calculate checksum from IPv4 header
   ↓
Put checksum into the Header Checksum field
   ↓
Packet travels
   ↓
Router receives packet
   ↓
Checks the IPv4 header
   ↓
Checksum valid? ── Yes → Forward
       │
       No
       ↓
    Discard

Header Checksum helps detect errors in the IPv4 header. Since the header can change at each router, the checksum is recalculated before forwarding.

# 12.Source IP Address

The Source IP Address field takes 32 bits and contains the IPv4 address of the device that originally sent the packet.

For example:Source IP = 192.168.1.10

It helps the destination know where the packet came from.

Source IP Address = address of the sender.

# 13. Destination IP Address

The Destination IP Address field also takes 32 bits and contains the IPv4 address of the device the packet is trying to reach.

For example:Destination IP = 192.168.1.20

Routers use the destination IP address to determine where the packet needs to go.

Destination IP Address = address of the intended receiver.

