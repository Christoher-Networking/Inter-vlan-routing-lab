# Inter-vlan-routing-lab
Inter-VLAN routing lab using router-on-a-stick with verification via PC-to-PC ICMP testing.
# Inter-VLAN Routing Lab (Router-on-a-Stick)

## Overview
This lab demonstrates the configuration and verification of inter-VLAN routing using a router-on-a-stick design. Multiple VLANs were created on a Layer 2 switch, with a single router interface providing Layer 3 routing between VLANs.

## Network Topology
- VLAN 10 – 192.168.10.0/24
- VLAN 20 – 192.168.20.0/24
- Trunk link between switch and router
- Router subinterfaces configured for each VLAN

## Objectives
- Create and assign VLANs
- Configure access and trunk ports
- Implement inter-VLAN routing
- Verify connectivity using ICMP (ping)
- Troubleshoot initial connectivity issues

## Verification
- Successful ping from VLAN 10 host to VLAN 20 host
- Successful return ping from VLAN 20 host to VLAN 10 host
- Verified default gateway connectivity

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- ICMP (ping)

## Skills Demonstrated
- VLAN configuration
- Trunking (802.1Q)
- Router subinterfaces
- Layer 2 and Layer 3 troubleshooting
- Network verification techniques
