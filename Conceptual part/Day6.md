# Day 6 – IPv4 Address

## 1. Introduction to IPv4

In this topic, I learned about **IPv4 addressing**.

IPv4 works at **Layer 3 – Network layer**.

An IPv4 address is a logical address assigned to a device's network interface. The address can be different depending on the network in which the device is connected.

In this topic, I mainly focused on **IPv4**.

## 2. IPv4 Address Structure

An IPv4 address contains **32 bits**.

These 32 bits are divided into four groups of 8 bits called **octets**.

32 bits = 4 octets

For example:

192.168.1.10

Here:

192  .  168  .  1  .  10
 ↑       ↑      ↑      ↑
Octet  Octet  Octet  Octet

Each octet can contain a value from:0 – 255

## 3. Network Portion and Host Portion

An IPv4 address contains:

Network portion
Host portion

The network portion identifies the network.

The host portion identifies the particular device/interface in that network.

The division between the network and host portions can be understood using the traditional IPv4 classes and, in modern networks, prefix lengths.

For example, in a traditional Class C network:

Network.Network.Network.Host

The first three octets represent the network portion and the last octet represents the host portion.

## 4. IPv4 Address Classes

IPv4 originally used a classful addressing system.

The class can be determined from the value of the first octet.

Class A

First octet:1 – 126

Structure:Network.Host.Host.Host

The first octet represents the network portion, while the remaining three octets represent the host portion.

Example:10.20.30.40

Class B

First octet:128 – 191

Structure:Network.Network.Host.Host

The first two octets represent the network portion and the remaining two octets represent the host portion.

Example:172.16.20.10

Class C
First octet:192 – 223

Structure:Network.Network.Network.Host

The first three octets represent the network portion and the last octet represents the host portion.

For example:192.138.56.5

Since the first octet is 192, it belongs to the traditional Class C range.

Therefore:

192.138.56 | 5
  Network  | Host

## 5. Loopback Address

IPv4 has a special range reserved for loopback communication:127.0.0.0 – 127.255.255.255

The most commonly used loopback address is:127.0.0.1

A loopback address refers back to the same device.

For example:

Computer
   |
   └── 127.0.0.1
          |
          ↓
      Same computer

We can test the local networking stack using:

ping 127.0.0.1
Does a Class C device have a different loopback address?No.

## The loopback address is not based on whether the device has a Class A, B, or C address.

For example, a device may have:192.168.1.10 as its normal IP address and still use:127.0.0.1 as its loopback address.

The 127.0.0.0/8 range is specially reserved for loopback.

## 6. Network Address

The network address represents the network itself.

To find the network address, the host portion is set to all 0s.

For example:192.168.1.10

If the last octet is the host portion:

Network = 192.168.1
Host    = 10

The network address becomes:192.168.1.0

## 7. Broadcast Address

The broadcast address is used to communicate with all hosts in a network.

To find the broadcast address, the host portion is set to all 1s.

For example:192.168.1.0

If the last octet is the host portion:Broadcast = 192.168.1.255

So:

Network address   → 192.168.1.0
Broadcast address → 192.168.1.255

## 8. First and Last Usable Addresses

The first usable host address is normally:

Network address + 1

The last usable host address is normally:

Broadcast address - 1

For example:

Network address   → 192.168.1.0
First usable      → 192.168.1.1
Last usable       → 192.168.1.254
Broadcast address → 192.168.1.255

## 9. Number of Networks and Hosts

The number of possible addresses can be calculated using:2^n

where n is the number of bits being considered.

For example, if there are 8 host bits:2^8 = 256

Traditionally, two of these addresses are reserved for:

Network address
Broadcast address

Therefore:256 - 2 = 254 usable host addresses

## 10. IP Addresses and Interfaces

A device can have multiple network interfaces, and each Layer 3 interface can have its own IP address.

For example, a router can have:Router R1

G0/0 → 192.168.1.1
G0/1 → 192.168.2.1

Each interface can belong to a different network.

This allows the router to connect multiple networks.

## 11. Does a Switch Have an IP Address?

A Layer 2 switch mainly works using MAC addresses, so its physical switch ports normally do not need individual IP addresses.

However, a switch can have an IP address for management purposes.

For example, a switch can have a management IP address that allows an administrator to access the switch remotely.

So:

Switch physical ports
        ↓
   Layer 2
        ↓
   MAC addresses

while a management interface can have:

IP address
    ↓
Layer 3 management

## 12. Cisco IOS Commands
Show IP Interface Brief

The command:

show ip interface brief

is used to quickly check the status and IP configuration of interfaces.

Example:

R1# show ip interface brief

It shows information such as:

Interface
IP address
Status
Protocol

## 13. Configuring an IP Address

First, enter global configuration mode:

R1# configure terminal

Then enter the required interface:

R1(config)# interface gigabitEthernet 0/0

Assign the IP address and subnet mask:

R1(config-if)# ip address 192.168.1.1 255.255.255.0

Then enable the interface:

R1(config-if)# no shutdown

The no shutdown command enables the interface if it was administratively disabled.

We can then check the interface using:

R1# show ip interface brief