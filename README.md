# NEXORA – Enterprise Network Infrastructure

## Project Overview
NEXORA is a multi-branch enterprise network infrastructure designed and implemented using Cisco Packet Tracer. The project connects the Surat Head Office with Ahmedabad and Mumbai branches using dynamic routing and enterprise switching technologies.

## Network Architecture
- Surat Head Office
- Ahmedabad Branch
- Mumbai Branch
- Centralized server network

## Technologies Implemented
- VLAN Configuration and VTP
- IEEE 802.1Q Trunking
- Inter-VLAN Routing (Router-on-a-Stick)
- Multi-Area OSPF Routing
- Centralized DHCP with DHCP Relay
- Extended ACL for Network Security
- SSH Remote Device Management
- Rapid-PVST and Root Bridge Configuration

## VLAN and IP Addressing Plan

| VLAN | Department / Network | Subnet | Gateway |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT Department | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Server Network | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Ahmedabad Branch | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Mumbai Branch | 192.168.50.0/24 | 192.168.50.1 |

## WAN Addressing

| Connection | IP Address |
|---|---|
| HQ – Ahmedabad | 10.10.10.1/30 – 10.10.10.2/30 |
| HQ – Mumbai | 10.10.20.1/30 – 10.10.20.2/30 |

## Security Implementation
- SSH version 2 for secure remote management.
- Extended ACL restricts IT VLAN access to the server VLAN.
- VLAN segmentation separates departments and branch networks.

## Verification
The project includes testing of:
- OSPF neighbor relationships and learned routes.
- DHCP address allocation.
- Inter-VLAN and branch-to-branch connectivity.
- ACL traffic restrictions.
- SSH remote access.

## Project Structure
- `Packet-Tracer/` – Complete Packet Tracer project file.
- `Topology/` – Network topology screenshot.
- `Configurations/` – Configuration evidence screenshots.
- `Verification/` – Connectivity testing evidence.
- `Documentation/` – Additional project documentation.

## Software
Cisco Packet Tracer

## Project Purpose
This project demonstrates practical CCNA networking concepts, enterprise network design, routing, switching, and basic network security implementation.