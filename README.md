# OSPF Dynamic Routing Between Two LAN Networks

## Project Overview
This project demonstrates the configuration and implementation of **OSPF (Open Shortest Path First)** dynamic routing between two separate LAN networks using Cisco Packet Tracer.

The topology consists of two Cisco 2811 routers connected through a serial WAN link. Each router connects to a local LAN containing a switch, PC, and server.

## Network Topology

![OSPF Network Topology](OSPF%20Protocol.png)

## Devices Used
- 2 × Cisco 2811 Routers
- 2 × Cisco 2960 Switches
- 2 × PCs
- 2 × Servers
- Serial WAN Connection

## IP Addressing Scheme

| Device | Interface / Network | IP Address |
|---|---|---|
| Router0 | FastEthernet0/0 | 192.168.1.1 |
| Router0 | Serial0/2/0 | 10.0.0.1 |
| Router1 | Serial0/2/0 | 10.0.0.2 |
| Router1 | FastEthernet0/0 | 192.168.2.1 |
| PC0 | FastEthernet0 | 192.168.1.2 |
| Server0 | FastEthernet0 | 192.168.1.3 |
| PC1 | FastEthernet0 | 192.168.2.2 |
| Server1 | FastEthernet0 | 192.168.2.3 |

**LAN Networks:**
- LAN 1: `192.168.1.0/24`
- LAN 2: `192.168.2.0/24`
- WAN Link: `10.0.0.0/30`

## Technologies & Concepts
- OSPF Dynamic Routing
- Cisco IOS Configuration
- IPv4 Addressing and Subnetting
- Serial WAN Connectivity
- Router and Switch Configuration
- Routing Table Verification

## Verification Commands

The following Cisco IOS commands were used for configuration and verification:

```bash
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
```

## Learning Outcomes
- Understanding OSPF dynamic routing.
- Establishing communication between separate LAN networks.
- Configuring serial WAN connections between routers.
- Learning how routers exchange routing information.
- Verifying OSPF-learned routes through routing tables.

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI

## Project Information
**Project Number:** 05  
**Category:** CCNA Networking Lab  
**Protocol:** OSPF  
**Platform:** Cisco Packet Tracer

---

*This project is part of my ongoing CCNA networking practice and hands-on networking portfolio.*
