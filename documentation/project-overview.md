# Project Overview

## Introduction
NEXUS TECHNOLOGIES is a multi-site enterprise network connecting a Head Office (HQ), Branch 1 (B1), Branch 2 (B2), and an upstream ISP. The design provides segmented departmental networks, centralized services, dynamic routing and external connectivity.

## Objectives
- Build a scalable enterprise topology in Cisco Packet Tracer.
- Separate departments and user groups using VLANs.
- Provide IPv4 connectivity within and between sites.
- Use OSPFv2 for dynamic route exchange.
- Centralize DHCP, DNS and web services at HQ.
- Provide a dedicated FTP file server.
- Enable outbound connectivity using NAT/PAT.
- Test network connectivity and services.

## Sites and equipment
- HQ: HQ-R1, two Catalyst 3560 core switches, three Catalyst 2960 access switches and two servers.
- B1: B1-R1, one Catalyst 3560 core switch and two Catalyst 2960 access switches.
- B2: B2-R1, one Catalyst 3560 core switch and two Catalyst 2960 access switches.
- ISP: ISP-R1 provides the simulated upstream network.

## Server roles

| Device | Address | Role |
|---|---|---|
| HQ-SERVER1 | 10.10.0.226/28 | DHCP, DNS, HTTP and HTTPS |
| HQ-SERVER2 | 10.10.0.227/28 | FTP file server |

Both servers use 10.10.0.225 as their default gateway and 10.10.0.226 as DNS server.

## Technologies
Cisco Packet Tracer, VLANs, 802.1Q trunking, IPv4 subnetting, inter-VLAN routing, OSPFv2, DHCP, DNS, HTTP, HTTPS, FTP and NAT/PAT.

## Scope
The completed and tested implementation is IPv4-focused. IPv6 was not completed and is outside the verified scope.
