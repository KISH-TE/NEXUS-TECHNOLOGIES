<!-- Project brand -->
<p align="center"><img src="assets/branding/nexus-logo.png" alt="NEXUS TECHNOLOGIES" width="220"></p>
<h1 align="center">NEXUS TECHNOLOGIES</h1>
<h3 align="center">Enterprise Network Infrastructure Design &amp; Implementation</h3>
<p align="center"><strong>Multi-site • Segmented • Dynamically Routed • Centrally Managed</strong></p>
<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-1677B8">
  <img alt="Network" src="https://img.shields.io/badge/Network-IPv4-246B45">
  <img alt="Routing" src="https://img.shields.io/badge/Routing-OSPFv2-6F42C1">
  <img alt="Status" src="https://img.shields.io/badge/Simulation-Implemented-success">
</p>

---

## Executive overview

This repository documents the design, implementation and verification of the **NEXUS TECHNOLOGIES enterprise network**. The simulated organization operates across a Head Office and two branch locations, connected through routed WAN links and an upstream ISP.

The solution combines departmental network segmentation, dynamic routing, centralized infrastructure services and edge address translation. It is built in Cisco Packet Tracer and demonstrates how a structured enterprise network can support communication between teams and locations while keeping essential services centrally available.

**The deliverable includes the Packet Tracer project, network design documentation, IPv4 addressing plan, service records and verification results.**

## Network at a glance

| Area | Implementation |
|---|---|
| Organization | Head Office, Branch 1, Branch 2 |
| WAN / edge | Routed site-to-site links and simulated ISP |
| Switching | Catalyst 3560 core and Catalyst 2960 access switches |
| Segmentation | Department, guest, server and management VLANs |
| Dynamic routing | OSPFv2 |
| Addressing | IPv4, enterprise block 10.10.0.0/16 |
| Network services | DHCP, DNS, HTTP, HTTPS and FTP |
| Edge translation | NAT/PAT on HQ-R1 |
| Simulation platform | Cisco Packet Tracer |

## Architecture

~~~mermaid
flowchart TB
    ISP["ISP-R1<br/>Simulated ISP"]
    HQ["HQ-R1<br/>Head Office Router"]
    B1["B1-R1<br/>Branch 1 Router"]
    B2["B2-R1<br/>Branch 2 Router"]
    ISP --- HQ
    HQ --- B1
    HQ --- B2
    B1 --- B2
    HQ --- HCORE["HQ Core Layer<br/>2 × Catalyst 3560"]
    HCORE --- HACCESS["HQ Access Layer<br/>3 × Catalyst 2960"]
    HCORE --- SERVICES["HQ Server Network<br/>2 Central Servers"]
    B1 --- C1["B1 Core<br/>Catalyst 3560"]
    C1 --- A1["B1 Access<br/>2 × Catalyst 2960"]
    B2 --- C2["B2 Core<br/>Catalyst 3560"]
    C2 --- A2["B2 Access<br/>2 × Catalyst 2960"]
~~~

This is a logical overview. The saved Packet Tracer file contains the simulation topology and device-level connections.

## Key capabilities

- **Multi-site connectivity:** HQ, Branch 1 and Branch 2 communicate over routed IPv4 links.
- **Departmental segmentation:** VLANs separate engineering, administration, finance, sales, support, operations, customer service, guest, server and management networks.
- **Dynamic route exchange:** OSPFv2 distributes routes between enterprise sites.
- **Centralized services:** HQ hosts DHCP, DNS and corporate web services.
- **File access:** A second HQ server provides FTP service.
- **Edge connectivity:** HQ-R1 performs NAT/PAT towards the simulated ISP.

## Site infrastructure

| Site | Router | Core layer | Access layer |
|---|---|---|---|
| Head Office | HQ-R1 — Cisco 1941 | HQ-CORE-1, HQ-CORE-2 — Catalyst 3560 | HQ-SW1, HQ-SW2, HQ-SW3 — Catalyst 2960 |
| Branch 1 | B1-R1 — Cisco 2911 | B1-CORE — Catalyst 3560 | B1-SW1, B1-SW2 — Catalyst 2960 |
| Branch 2 | B2-R1 — Cisco 2911 | B2-CORE — Catalyst 3560 | B2-SW1, B2-SW2 — Catalyst 2960 |
| ISP | ISP-R1 — Cisco 2911 | — | — |

### Central server roles

| Host | IPv4 address | Responsibility |
|---|---|---|
| HQ-SERVER1 | 10.10.0.226/28 | DHCP, DNS, HTTP and HTTPS |
| HQ-SERVER2 | 10.10.0.227/28 | FTP file service |

### Published DNS records

| Hostname | Resolves to | Purpose |
|---|---|---|
| nexus.com | 10.10.0.226 | Corporate website |
| www.nexus.com | 10.10.0.226 | Corporate website |
| dns.nexus.com | 10.10.0.226 | DNS host |
| files.nexus.com | 10.10.0.227 | File server |

## Verification snapshot

The following functions were exercised successfully in the Packet Tracer simulation:

| Verification area | Outcome |
|---|---|
| IPv4 reachability within and between sites | **PASS** |
| OSPFv2 route exchange | **PASS** |
| DHCP client addressing | **PASS** |
| DNS hostname resolution | **PASS** |
| Corporate website over HTTP/HTTPS | **PASS** |
| FTP file service | **PASS** |
| NAT/PAT translations | **PASS** |

These results describe the simulated environment. They are not a claim of a production deployment or an independent security audit.

## Explore the repository

| Folder / file | Contents |
|---|---|
| [packet-tracer/](packet-tracer/) | Final Cisco Packet Tracer simulation |
| [documentation/](documentation/) | Project brief, topology, addressing, VLANs, routing, services, security and tests |
| [configurations/](configurations/) | Location for sanitized router and switch configurations |
| [diagrams/](diagrams/) | Network diagrams and implementation screenshots |
| [assets/branding/](assets/branding/) | NEXUS project identity asset |

### Technical documentation

- [Project overview](documentation/project-overview.md)
- [Network topology and device inventory](documentation/network-topology.md)
- [IPv4 addressing plan](documentation/ip-addressing.md)
- [VLAN design](documentation/vlan-design.md)
- [Routing and NAT/PAT](documentation/routing-and-nat.md)
- [Network services](documentation/network-services.md)
- [Security and management notes](documentation/security.md)
- [Testing and results](documentation/testing-and-results.md)

## Run the simulation

1. Install a compatible version of **Cisco Packet Tracer**.
2. Open [NEXUS-ENTERPRISE-NETWORK-FINAL.pkt](packet-tracer/NEXUS-ENTERPRISE-NETWORK-FINAL.pkt).
3. Allow the topology to load, then inspect the HQ and branch network layers.
4. Use the documentation to understand the addressing, routing and service design.
5. Re-run the connectivity and service checks described in the testing guide.

## Scope and engineering notes

- The documented and verified implementation is **IPv4-focused**. IPv6 was not completed and is not represented as a working project feature.
- Security documentation distinguishes confirmed design elements from controls that still require configuration evidence.
- Device configuration exports should be sanitized before publication. **Never commit passwords, shared secrets, private keys or live credentials.**
- The Packet Tracer simulation is an educational / portfolio implementation, not a substitute for production testing, change control or a formal security assessment.

## Project ownership

**Project:** NEXUS TECHNOLOGIES — Enterprise Network Design  
**Repository:** [KISH-TE/NEXUS-TECHNOLOGIES](https://github.com/KISH-TE/NEXUS-TECHNOLOGIES)  
**Platform:** Cisco Packet Tracer

---
<p align="center"><strong>Designed, configured, tested and documented as an end-to-end enterprise networking project.</strong></p>
