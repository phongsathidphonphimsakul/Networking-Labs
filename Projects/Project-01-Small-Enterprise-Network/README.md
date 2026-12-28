# Project 01 - Small Enterprise Network

## Overview
Designed and configured a small enterprise network using Cisco Packet Tracer.

The network separates IT and HR departments into different VLANs and provides inter-VLAN communication through Router-on-a-Stick.

## Objectives
- Create separate VLANs for IT and HR departments.
- Configure access and trunk ports.
- Implement inter-VLAN routing.
- Configure DHCP for automatic IP address assignment.
- Apply Access Control Lists (ACLs) to control network traffic.

## Network Topology
- 1 Cisco 2911 Router
- 2 Cisco 2960 Switches
- 4 End Devices

## VLAN and IP Addressing

| Department | VLAN | Network | Default Gateway |
|---|---:|---|---|
| IT | 10 | 192.168.10.0/24 | 192.168.10.1 |
| HR | 20 | 192.168.20.0/24 | 192.168.20.1 |

## Technologies Used
- Cisco Packet Tracer
- VLAN
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- IPv4

## Implementation Progress
- [x] VLAN Configuration
- [x] Access Port Configuration
- [x] Trunk Configuration
- [x] Inter-VLAN Routing
- [x] DHCP Configuration
- [x] ACL Configuration
- [ ] Final Connectivity Testing

## Verification
- Verified router subinterfaces using `show ip interface brief`.
- Verified DHCP leases using `show ip dhcp binding`.
- Confirmed that four PCs received IP addresses automatically.

## What I Learned
This project helped me understand VLAN segmentation, trunk links, inter-VLAN routing, and DHCP configuration in a simulated enterprise network.

## Tools
Cisco Packet Tracer
