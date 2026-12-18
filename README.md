# NEXUS TECHNOLOGIES — Enterprise Network Design

A multi-site enterprise network designed and implemented in Cisco Packet Tracer, connecting the Head Office (HQ), Branch 1 (B1), Branch 2 (B2), and an ISP network.

## Project highlights
- Departmental segmentation using VLANs and IPv4 subnets.
- Inter-VLAN and inter-site routing using OSPFv2.
- Centralized DHCP, DNS, HTTP and HTTPS services at HQ.
- Dedicated FTP file server at HQ.
- Internet-bound connectivity through NAT/PAT on HQ-R1.
- Successful end-to-end IPv4 and service testing.

## Infrastructure

| Site | Router | Core switches | Access switches |
|---|---|---|---|
| HQ | HQ-R1 (Cisco 1941) | HQ-CORE-1, HQ-CORE-2 (Catalyst 3560) | HQ-SW1, HQ-SW2, HQ-SW3 (Catalyst 2960) |
| Branch 1 | B1-R1 (Cisco 2911) | B1-CORE (Catalyst 3560) | B1-SW1, B1-SW2 (Catalyst 2960) |
| Branch 2 | B2-R1 (Cisco 2911) | B2-CORE (Catalyst 3560) | B2-SW1, B2-SW2 (Catalyst 2960) |
| ISP | ISP-R1 (Cisco 2911) | — | — |

Two HQ servers are deployed:
- HQ-SERVER1 — DHCP, DNS, HTTP and HTTPS (10.10.0.226/28).
- HQ-SERVER2 — FTP file server (10.10.0.227/28).

## Routing, addressing and services
The enterprise uses 10.10.0.0/16. OSPFv2 provides dynamic IPv4 routing between sites. HQ-R1 connects to ISP-R1 over 203.0.113.0/30 and performs NAT/PAT for enterprise traffic.

DNS records tested:
- www.nexus.com → 10.10.0.226
- nexus.com → 10.10.0.226
- dns.nexus.com → 10.10.0.226
- files.nexus.com → 10.10.0.227

## Verification summary

| Test | Result |
|---|---|
| IPv4 connectivity within and between sites | PASS |
| OSPFv2 routing | PASS |
| DHCP address assignment | PASS |
| DNS name resolution | PASS |
| Corporate website over HTTP/HTTPS | PASS |
| FTP file service | PASS |
| NAT/PAT translations | PASS |

**Scope note:** This is an IPv4-focused implementation. IPv6 configuration was not completed and is not claimed as a verified feature.

## Repository layout
- documentation/ — design, addressing, services and test documentation
- configurations/routers/ — exported router configurations
- configurations/switches/ — exported switch configurations
- diagrams/ — topology diagrams and screenshots
- packet-tracer/ — final Packet Tracer project file

The documentation has been added. The final .pkt file, topology images and sanitized device configurations still need to be uploaded to their folders. Never commit passwords or secrets.

## Opening the project
1. Install Cisco Packet Tracer.
2. Download the project file from packet-tracer/ after it has been uploaded.
3. Open it in Packet Tracer and consult the documentation directory.

**Author:** KISH-TE
