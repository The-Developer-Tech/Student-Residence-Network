Wireless Network Infrastructure – Cisco Packet Tracer

Project Overview

This project demonstrates the design, configuration and simulation of a segmented wireless network infrastructure using Cisco Packet Tracer 8.2.

The network is designed to provide wireless connectivity to multiple end-user devices across three logically separated VLANs.

A Cisco 3560 multilayer switch serves as the central switching infrastructure, connecting access switches and wireless access points. Router 1 handles inter-VLAN routing through a Router-on-a-Stick configuration and provides automatic IP address allocation using DHCP.

The network also incorporates ISP routers to represent connectivity to external networks.

Network Topology

"Wireless Network Topology" (topology.png)

Network Architecture

The infrastructure consists of:

- Cisco 3560-24PS Multilayer Switch.
- Cisco 2960-24TT Access Switches.
- Three Wireless Access Points.
- Router 1 for inter-VLAN routing and DHCP.
- ISP routers for external network connectivity.
- Wireless laptops and desktop computers.
- Network printers.
- Three logically separated VLAN segments.

VLAN Structure

The network is divided into three VLANs to provide logical separation of connected devices.

VLAN| Network Segment
VLAN 10| Wireless Network Segment 1
VLAN 20| Wireless Network Segment 2
VLAN 30| Wireless Network Segment 3

Each VLAN represents a separate logical broadcast domain within the network.

Technologies and Equipment

- Cisco Packet Tracer 8.2
- Cisco ISR Routers
- Cisco 3560 Multilayer Switch
- Cisco 2960 Access Switches
- Wireless Access Points
- Virtual LANs (VLANs)
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Dynamic Host Configuration Protocol (DHCP)
- IP Addressing and Subnetting
- Ethernet and Wireless Connectivity

Network Design and Configuration

1. VLAN Configuration

Three VLANs are implemented to logically separate network segments and organise connected devices.

2. Switching Infrastructure

A Cisco 3560 multilayer switch provides the central switching infrastructure, connecting the access switches and facilitating communication across the network infrastructure.

3. Router-on-a-Stick

Router 1 is configured to handle inter-VLAN routing using the Router-on-a-Stick approach.

802.1Q encapsulated subinterfaces allow the router to communicate with the different VLANs through a trunk connection.

4. DHCP Configuration

DHCP services are configured on Router 1 to automatically allocate IP addresses and other network parameters to connected end-user devices.

Separate DHCP pools are configured for the respective VLAN subnets.

5. Wireless Connectivity

Wireless access points provide network access to laptops and other wireless devices.

The access points connect to the wired switching infrastructure, allowing wireless clients to access their designated network segments.

6. External Network Connectivity

ISP routers are incorporated to represent external network connectivity.

Routing configurations facilitate communication between the internal network infrastructure and external networks.

Network Objectives

- Design and implement a functional wireless network infrastructure.
- Implement VLANs for logical network segmentation.
- Configure switching infrastructure.
- Establish trunk links between network devices.
- Implement Router-on-a-Stick for inter-VLAN routing.
- Configure DHCP for automatic IP address allocation.
- Provide wireless connectivity to end-user devices.
- Connect network printers and other devices.
- Establish external network connectivity.
- Test and troubleshoot network communication.

Testing and Verification

The network can be evaluated through the following verification procedures:

- Verify VLAN creation and assignments.
- Verify trunk link configurations.
- Inspect router subinterfaces.
- Verify DHCP address allocation.
- Perform ping tests between connected devices.
- Test communication between different VLANs.
- Verify routing configurations.
- Test connectivity towards external networks.

Project Files

File| Description
"Wireless Network.pkt"| Cisco Packet Tracer network simulation
"topology.png"| Wireless network topology diagram
"README.md"| Project documentation

Conclusion

This project demonstrates practical networking skills in wireless infrastructure design, VLAN segmentation, switching, routing, DHCP configuration and network troubleshooting.

It provides hands-on experience with enterprise-style network infrastructure concepts using Cisco Packet Tracer.

##New Topology

![Student Residence Network Topology](Topology (2).png)
