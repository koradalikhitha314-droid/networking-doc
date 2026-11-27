# Day 3 - TCP/IP Model and Encapsulation and Decapsulation

## Protocols

A protocol is basically a set of rules used for communication between devices.

Different types of communication use different protocols.

simply it is a language to communicate between devices.

Examples:

- HTTP - Web communication
- FTP - File transfer
- SMTP - Email,etc..

# TCP/IP Model

Transferring data from one device to another involves many different tasks. Instead of doing everything as one process, the TCP/IP model divides the work into different layers.

The 5-layer TCP/IP model is:
   
   5. Application
   4. Transport
   3. Internet
   2. Network Access
   1. Physical

Each layer has its own responsibility to do a complete task.
![alt text](tcp_ip.jpg)

## Application Layer(layer 5)

To ask my question to another device which language(protocol) should I use??

The Application layer deals with the type of communication or application protocol being used.

example:http,ftp,smp,etc..

# NOTE:
   This layer 5 works for user interface requests like http,smtp,...but when it comes to stp protocol then this layer is skipped ,because os directly communicate with other.

## Transport Layer(layer 4)

The Transport layer deals with which application or service should receive the data.
   HTTP  -> Port 80
   HTTPS -> Port 443
   FTP   -> Port 21
Not just finding the port but also it handles some tasks.
Ensures reliable and efficient delivery of data between devices, managing segmentation, ordering, and retransmission as needed.

    Breaks large messages into packets and reassembles them at the destination.
    TCP checks for errors, resends lost data, and ensures correct order.
    UDP provides low-latency, connectionless delivery without error checking.
    Prevents the receiver from being overwhelmed by regulating data flow.
    Uses port numbers to allow multiple applications to share the network simultaneously.

So, after identifying the type of communication, the port number helps identify the particular service or application.

## Internet Layer(layer 3)

After finding the service to which device should i send??

The Internet layer deals with which device/network the data should be sent to.

It uses IP addresses to identify the source and destination.

The destination IP helps routers determine where to forward the packet.

## Network Access Layer(layer 2)

To transfer data from one device to another, there may be multiple devices between the source and destination.

The Network Access layer handles communication over the local network/link. It uses **MAC addresses** to identify devices for local delivery.

**Switches** mainly work at this layer and use MAC addresses to forward Ethernet frames to the appropriate device on the local network.



## Physical Layer(layer 1)

The Physical layer deals with sending the data as bits over the physical medium.

Depending on the medium, the bits can be represented using:

Copper  -> Electrical signals
Fiber  -> Light signals
Wireless -> Radio signals

This connects with the cables and interfaces.

# Encapsulation

When data is sent from one device to another, it moves down through the layers.

Each layer performs its own work and adds its information before passing the result to the next layer.
![alt text](encapsulation.jpg)

This process of adding information as the data moves down through the layers is called encapsulation.

# Decapsulation

When the data reaches the receiving device, the process happens in the opposite direction.

While sending, the data moves through the layers from:

5 -> 4 -> 3 -> 2 -> 1

While receiving, it moves from:

 1 -> 2 ->3 -> 4 -> 5 

This process is called decapsulation.

## Physical layer(1)

Layer 1 receives the physical signals and interprets them as bits.

  Electrical signals -> Bits
  Light signals      -> Bits
  Radio signals      -> Bits

The bits are then passed to Layer 2.

## Network Access Layer

Now Layer 2 works on the received frame.

MAC addresses are used for communication over the local link. The device checks the Layer 2 information to make sure the frame is meant for it.

After processing the Layer 2 information, the packet is passed to Layer 3.

## Internet Layer

Now Layer 3 works on the packet.

It checks the IP addressing information, including the source and destination IP addresses.

This helps the device understand where the packet came from and where it was supposed to go.

After Layer 3 finishes its work, the data is passed to Layer 4.

## Transport Layer

Now Layer 4 works on the segment.

It checks the port information to determine which application or service should receive the data.

## Application Layer

Finally, the actual application data reaches Layer 5.

The application can now understand the request and process it.

For example, if the request was for a web service, the web application can process the request and prepare a response.