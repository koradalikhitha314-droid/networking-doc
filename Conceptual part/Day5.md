# Day 5 – Ethernet LAN Switching

## 1. Connecting Day 5 With Day 3

In Day 3, I learned about the **TCP/IP model, encapsulation, packets, frames, and how data moves through a network**.

In this topic, I was introduced to the **OSI (Open Systems Interconnection) model**, which is a 7-layer reference model:

1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

The OSI model and TCP/IP model describe similar networking concepts, but they organize the layers differently.

The top three OSI layers — **Application, Presentation, and Session** — are generally combined into the **Application layer** in the TCP/IP model.

The OSI **Network layer** corresponds roughly to the **Internet layer** in the TCP/IP model.

The OSI **Data Link and Physical layers** are commonly represented as the **Network Access layer** in the 4-layer TCP/IP model.

Since I already learned the basic networking concepts through the TCP/IP model in Day 3, I will not repeat all the layers again. Instead, this topic focuses mainly on the **Data Link layer**, especially **Ethernet frames, MAC addresses, ARP, and LAN switching**.

## 2. Application, Presentation and Session Layers

Although these three layers are combined into the Application layer in the TCP/IP model, the OSI model separates their responsibilities.

### Application Layer

The Application layer is where applications use network protocols to communicate.

Some examples are:

- HTTP – Web communication
- HTTPS – Secure web communication
- DNS – Domain name resolution
- FTP – File transfer
- SSH – Secure remote access

We can think of this layer as dealing with the application protocols being used for communication.

### Presentation Layer

The Presentation layer deals with how data is represented and formatted.

It can handle things such as:

- Data formatting
- Encoding
- Compression
- Encryption and decryption

For example, **TLS** provides encryption for protocols such as HTTPS.

However, in real-world TCP/IP networking, TLS does not perfectly belong to only one OSI layer. It is commonly considered to operate between the application and transport layers.

### Session Layer

The Session layer is responsible for establishing, managing, and terminating communication sessions.

It helps explain how communication sessions between applications can be maintained.

In modern TCP/IP networking, these responsibilities are often handled by application protocols rather than by a separate Session layer.

## 3. Networking Layers From a Security Perspective

Understanding the different networking layers is also useful for offensive security because different attacks can target different layers.

For example:

- **Layer 2 – Data Link:** ARP spoofing, MAC spoofing, MAC flooding
- **Layer 3 – Network:** IP spoofing
- **Layer 4 – Transport:** Port scanning and attacks against TCP/UDP services
- **Application layer:** Attacks against HTTP, DNS, SSH, and other application protocols

For example, by understanding the **IPv4 header** at Layer 3, we can understand techniques such as IP spoofing.

Similarly, because port numbers belong to the Transport layer, **port scanning** is related to Layer 4 and can be used to discover services running on a target.

Therefore, understanding what information exists at each layer helps us understand where different attacks can occur.

## 4. Encapsulation – Revisiting Day 3

In Day 3, I learned about the concept of **encapsulation**.

When data is sent through a network, each layer adds its own information.

Conceptually:
Application Data
       ↓
     Segment
       ↓
      Packet
       ↓
      Frame
       ↓
      Bits

      For Ethernet communication, the IP packet is encapsulated inside an Ethernet frame.

Conceptually:

Ethernet Frame
┌─────────────────────────────────────────┐
│ Ethernet Header                         │
│                                         │
│      ┌───────────────────────────┐      │
│      │        IP Packet          │      │
│      └───────────────────────────┘      │
│                                         │
│ Ethernet Trailer – FCS                  │
└─────────────────────────────────────────┘

This is important for understanding switching because a Layer 2 switch primarily examines the Ethernet frame, especially its MAC addresses.

5. Ethernet Frame

An Ethernet II frame can be represented as:

Preamble | SFD | Destination MAC | Source MAC | Type | Data | FCS

The main parts I learned are:

Preamble
SFD
Destination MAC
Source MAC
Type
Data
FCS
Preamble

The Preamble is 7 bytes long.

It consists of an alternating pattern of 0s and 1s.

Its purpose is to help the receiving device synchronize with the incoming Ethernet signal.

In simple terms, we can think of it as:"Get ready, an Ethernet frame is about to arrive."

SFD – Start Frame Delimiter

The SFD (Start Frame Delimiter) is 1 byte long.

It indicates that the Preamble has ended and that the actual Ethernet frame is beginning.

Preamble → Synchronization
SFD      → Indicates the start of the frame
6. Destination and Source MAC Addresses

An Ethernet frame contains two MAC addresses:

Destination MAC → 6 bytes
Source MAC      → 6 bytes

For example:

Destination MAC: AA:AA:AA:AA:AA:AA
Source MAC:      BB:BB:BB:BB:BB:BB

The Destination MAC address identifies where the frame is intended to go.

The Source MAC address identifies the device that sent the frame.

A Layer 2 switch uses these MAC addresses when deciding where to forward the frame.

7. Type / Length Field

After the Source MAC address comes the Type/Length field.

For Ethernet II, values 1536 (0x0600) and above identify an EtherType.

Values 1500 (0x05DC) and below can represent the payload length in IEEE 802.3 framing.

Some common EtherTypes are:

0x0800 → IPv4
0x0806 → ARP
0x86DD → IPv6

Therefore, this field helps identify what protocol is contained inside the Ethernet frame.

For example:

Ethernet Frame
      ↓
Type = 0x0800
      ↓
IPv4 packet is inside
8. FCS – Frame Check Sequence

The FCS (Frame Check Sequence) is 4 bytes and is located at the end of the Ethernet frame.

It is used to detect whether the frame was corrupted during transmission.

FCS uses a CRC (Cyclic Redundancy Check) calculation.

The sender calculates a value based on the frame contents.

The receiver performs the calculation again and compares the result.

If the values do not match, the frame is considered corrupted.

FCS → Field used for error detection
CRC → Calculation used to check the frame

The FCS is part of the Ethernet trailer, not the Ethernet header.

9. MAC Address

A MAC address (Media Access Control address) is a Layer 2 address used by Ethernet devices.

A traditional Ethernet MAC address is:

48 bits
6 bytes
12 hexadecimal characters

Example:

00:1A:2B:3C:4D:5E

The MAC address can be divided into two main parts:

00:1A:2B | 3C:4D:5E
    ↓           ↓
   OUI      Interface-specific

The first 24 bits (3 bytes) traditionally identify the organization associated with the address. This is called the OUI (Organizationally Unique Identifier).

The remaining 24 bits identify the interface.

10. BIA – Burned-In Address

A hardware-assigned MAC address is often referred to as a BIA (Burned-In Address).

It is associated with the network interface by the manufacturer.

However, a MAC address should not be considered absolutely permanent.

Modern systems can use:

Locally administered MAC addresses
Virtual MAC addresses
MAC randomization
Software-configured MAC addresses

Therefore, it is better to think of a MAC address as a Layer 2 interface address rather than an absolutely permanent identity.

11. MAC Address vs IP Address

MAC addresses and IP addresses have different purposes.

MAC Address
Operates at Layer 2
Used for Ethernet communication
Traditional Ethernet MAC address is 48 bits
Used by switches for Layer 2 forwarding
IP Address
Operates at Layer 3
Used for logical network communication
IPv4 address is 32 bits
Used by routers for Layer 3 forwarding

A MAC address is mainly used for local Layer 2 communication, while an IP address is used for logical communication between networks.

An IP address does not automatically change simply because communication moves from LAN to WAN.

IP addresses can change because of things such as:

DHCP
Moving between networks
Interface configuration
NAT
Network design

For example, NAT can translate a private IP address into a public IP address when traffic leaves a private network.

12. How a Switch Works in a LAN

Now I can connect the Ethernet frame and MAC address concepts to LAN switching.

Consider a simple LAN:

             PC2
              |
              |
PC1 -------- SW1 -------- PC3

Suppose PC1 wants to communicate with PC2.

PC1 knows the IP address of PC2, but it does not know PC2's MAC address.

Before PC1 can send the normal unicast Ethernet frame, it needs to discover PC2's MAC address.

For IPv4, it uses ARP (Address Resolution Protocol).

13. ARP Request

PC1 sends an ARP Request.

Because PC1 does not yet know PC2's MAC address, the Ethernet destination MAC address is the broadcast address:

FF:FF:FF:FF:FF:FF

The ARP request essentially asks:

"Who has this IP address? Tell me your MAC address."

The frame is sent to the switch.

14. What the Switch Does With the ARP Request

Suppose PC1 is connected to:

FastEthernet0/1

When the switch receives the frame, it examines the source MAC address.

The switch learns:

PC1-MAC → Fa0/1

and stores this information in its MAC address table.

The switch then checks the destination MAC:

FF:FF:FF:FF:FF:FF

This is a broadcast address.

Therefore, the switch floods the broadcast frame out the other appropriate ports.

For example:

             PC2
              ↑
              |
PC1 →        SW1
              |
              ↓
             PC3

Both PC2 and PC3 receive the ARP Request.

PC2 recognizes that the requested IP address belongs to it.

15. ARP Reply

PC2 sends an ARP Reply containing its MAC address.

This reply is normally sent as a unicast frame back toward PC1.

When the switch receives the reply, it learns PC2's source MAC address as well:

MAC Address       Port
PC1-MAC           Fa0/1
PC2-MAC           Fa0/2

PC1 now learns the mapping:

PC2 IP → PC2 MAC

The ARP process is complete.

16. Sending the Actual Frame

Now PC1 knows PC2's MAC address.

PC1 creates the Ethernet frame:

Source MAC      → PC1-MAC
Destination MAC → PC2-MAC

The switch receives the frame through Fa0/1.

It checks its MAC address table:

PC2-MAC → Fa0/2

The switch therefore forwards the frame only through Fa0/2.

It does not need to send the frame to PC3.

This is the basic idea of Ethernet LAN switching.

17. Broadcast vs Unicast
Broadcast

A broadcast frame is intended for all devices in the local broadcast domain.

Example:

FF:FF:FF:FF:FF:FF

The switch floods a broadcast frame out the appropriate ports.

Unicast

A unicast frame is intended for one particular destination.

If the switch knows:

PC2-MAC → Fa0/2

it forwards the frame only through Fa0/2.

This is how switches efficiently forward traffic inside a LAN.

18. After ARP – Ping

After PC1 has learned PC2's MAC address through ARP, PC1 can communicate with PC2 normally.

For example:

ping <PC2-IP>

The ping command uses ICMP, which operates at the Network/Internet layer in the TCP/IP model.

The ICMP message is carried inside an IP packet, which is then encapsulated inside an Ethernet frame when it needs to travel across the local Ethernet LAN.

Conceptually:

ICMP
 ↓
IP Packet
 ↓
Ethernet Frame
 ↓
Switch
 ↓
PC2

This connects the concepts of Layer 3 IP communication and Layer 2 Ethernet switching.

19. Commands Learned
View the ARP table

On a PC:

arp -a

On a Cisco IOS device:

show ip arp

This shows mappings between IPv4 addresses and MAC addresses.

View the switch MAC address table
show mac address-table

This shows the MAC addresses learned by the switch and the ports associated with them.

Clear Dynamic MAC Addresses

To clear dynamically learned MAC addresses:

clear mac address-table dynamic

To clear a specific MAC address:

clear mac address-table dynamic address <MAC-address>

To clear dynamically learned MAC addresses from a specific interface:

clear mac address-table dynamic interface <interface>

These commands are useful when troubleshooting or testing how a switch learns MAC addresses.