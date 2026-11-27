# Static Routing Lab

## Objective

Configure the PCs and routers and use static routing to enable communication between PC1 and PC2.

## topology
![alt text](Lab8.png)

## 1. Configure IP Addresses

First, IP addresses were configured on the PCs and router interfaces.

For the router interfaces, I used:
enable
configure terminal
interface <interface>
ip address <ip-address> <subnet-mask>
no shutdown
description <description>

After configuring the interfaces, I verified them using:

<show ip interface brief>

## 2. Configure Static Routes

Since the routers only know their directly connected networks, static routes were configured manually to reach the remote networks.

I used different static-route methods:

ip route <network> <netmask> <exit-interface>
ip route <network> <netmask> <next-hop>
ip route <network> <netmask> <exit-interface> <next-hop>

After configuring the routes, I verified the routing table using:

<do show ip route>

![alt text](Lab8.1.png)

# 3. Test Connectivity

Finally, I tested connectivity by pinging PC2 from PC1.

ping <PC2-IP>

![alt text](Lab8.2.png)

## Key Takeaway

Static routing allows an administrator to manually tell routers how to reach remote networks...
