# Day 2 - Interfaces, Ethernet and Cables

## Interfaces/Ports

Interfaces or ports are used to connect devices. Cables are used to physically connect the ports of different devices.

## Ethernet

Ethernet is a set of standards and rules used for communication in wired networks. These standards are defined by IEEE.

There are different types of Ethernet, such as:

- Fast Ethernet - 100 Mbps
- Gigabit Ethernet - 1 Gbps

Different Ethernet standards can have different speeds and other characteristics.

UTP cables are commonly used for Ethernet connections.

## UTP Cables

UTP stands for **Unshielded Twisted Pair**.

A UTP cable contains ""4 pairs of twisted wires"", giving a total of 8 wires.

let us consider 1 2 3 4 5 6 7 8.

The wires are twisted in pairs to reduce interference.

UTP cables commonly use RJ-45 connectors to connect the cable to Ethernet ports.

Devices such as pc,router and firewall uses:
  1, 2 - Transmit
  3, 6 - Receive

for switch it is opposite

## Straight-Through Cable

A straight-through cable has the same pin arrangement at both ends.When we want to connect pc to switch

![alt text](Straight.jpg)

## Crossover Cable

A crossover cable has the transmit and receive pairs crossed between the two ends.
![alt text](CrossOver.jpg)

Modern Ethernet devices often support Auto-MDI/MDIX, which can automatically detect and adjust the transmit and receive pairs. Because of this, a crossover cable is not always required today.

## Optical Fiber

Optical fiber uses light to transmit data instead of electrical signals through copper wires.

The data is converted into patterns of light pulses.UTP cable uses pairs of wires for trasmissiona and receiving but optical fiber uses different cables for receiving and transmitting.

There are two types of optical fibers one is single mode and another one multimode.

## UTP vs Optical Fiber

UTP uses electrical signals through copper wires, while optical fiber uses light.

UTP can be affected by electromagnetic interference, while fiber is not affected by electromagnetic interference.

Fiber can also support longer distances and is generally harder to tap without detection compared with copper.