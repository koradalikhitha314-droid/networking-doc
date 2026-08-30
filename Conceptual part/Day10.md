## Life of a Packet

The life of a packet describes how data travels from a source device to a destination device through switches and routers.

![alt text](LifeOfaPacket.png)
# 1. Packet Creation

PC1 wants to send data to PC4, which is on a remote network.

The data is encapsulated as:

Ethernet Header
+
IPv4 Header
+
Data

The IPv4 header contains:

Source IP → PC1's IP address
Destination IP → PC4's IP address

Since PC4 is on a remote network, PC1 sends the packet to its default gateway (R1).

# 2. ARP for the Default Gateway

PC1 needs the MAC address of R1 before it can send the Ethernet frame.

So PC1 sends an ARP Request:

Source MAC      → PC1's MAC
Destination MAC → Broadcast
Source IP       → PC1's IP
Target IP       → R1's IP

SW1 receives the broadcast and floods it within the local network.

R1 receives the ARP Request and sends an ARP Reply containing its MAC address.

Now PC1 knows R1's MAC address and can send the original packet to R1.

# 3. R1 Receives the Packet

R1 receives the Ethernet frame and processes the Layer 2 Ethernet header.

It then examines the Layer 3 IPv4 packet and checks the destination IP:

Destination IP = PC4's IP

R1 checks its routing table to determine where the packet should go next.

Because PC4 is on a remote network, R1 selects the appropriate next hop.

# 4. R1 Sends the Packet to the Next Hop

R1 needs the MAC address of the next-hop router.

If it doesn't already know it, R1 sends an ARP Request for the next-hop router's IP address.

The next-hop router replies with its MAC address.

R1 then creates a new Ethernet frame:

Source MAC      → R1's MAC
Destination MAC → Next-hop router's MAC

The IPv4 addresses remain:

Source IP      → PC1's IP
Destination IP → PC4's IP

The Ethernet header changes at every router hop, while the source and destination IP addresses remain the same.

# 5. Same Process Continues

Each router repeats the same process:

Receive frame
      ↓
Check destination IP
      ↓
Check routing table
      ↓
Find next hop
      ↓
ARP if required
      ↓
Create new Ethernet frame
      ↓
Forward packet

# 6. Packet Reaches PC4

When the packet reaches the router connected to PC4's network, the router forwards it toward PC4.

PC4 receives the Ethernet frame and decapsulates it to obtain the original data.

Key Point

Layer 3 (IP) determines where the packet should go, while Layer 2 (Ethernet) delivers it to the next hop on the current network.

Important: ARP is used to find the MAC address of the next device to receive the frame—first the default gateway, and later the next-hop router—not the MAC address of a remote PC.