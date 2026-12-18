# Network Topology

## Logical layout
The network uses a hierarchical arrangement at each site: a site router provides routed connectivity, a core switch aggregates the access layer, and access switches connect end devices.

~~~mermaid
flowchart TB
    ISP[ISP-R1] --- HQ[HQ-R1]
    HQ --- B1[B1-R1]
    HQ --- B2[B2-R1]
    B1 --- B2
    HQ --- HC1[HQ-CORE-1]
    HC1 --- HC2[HQ-CORE-2]
    HC1 --- HS1[HQ-SW1]
    HC2 --- HS2[HQ-SW2]
    HC2 --- HS3[HQ-SW3]
    HC1 --- SRV1[HQ-SERVER1: DHCP DNS Web]
    HC1 --- SRV2[HQ-SERVER2: FTP]
    B1 --- BC[B1-CORE]
    BC --- BS1[B1-SW1]
    BC --- BS2[B1-SW2]
    B2 --- C2[B2-CORE]
    C2 --- B2S1[B2-SW1]
    C2 --- B2S2[B2-SW2]
~~~

This is a logical overview. Consult the Packet Tracer file for exact physical port-to-port connections.

## Device inventory

| Site | Device | Model / role |
|---|---|---|
| ISP | ISP-R1 | Cisco 2911 router |
| HQ | HQ-R1 | Cisco 1941 router |
| HQ | HQ-CORE-1, HQ-CORE-2 | Catalyst 3560 core switches |
| HQ | HQ-SW1, HQ-SW2, HQ-SW3 | Catalyst 2960 access switches |
| HQ | HQ-SERVER1 | DHCP, DNS, HTTP and HTTPS |
| HQ | HQ-SERVER2 | FTP file server |
| B1 | B1-R1 | Cisco 2911 router |
| B1 | B1-CORE | Catalyst 3560 core switch |
| B1 | B1-SW1, B1-SW2 | Catalyst 2960 access switches |
| B2 | B2-R1 | Cisco 2911 router |
| B2 | B2-CORE | Catalyst 3560 core switch |
| B2 | B2-SW1, B2-SW2 | Catalyst 2960 access switches |

## WAN and transit links

| Link | Network | Endpoint addresses |
|---|---|---|
| HQ–B1 | 10.10.255.0/30 | HQ-R1: 10.10.255.1; B1-R1: 10.10.255.2 |
| HQ–B2 | 10.10.255.4/30 | HQ-R1: 10.10.255.5; B2-R1: 10.10.255.6 |
| B1–B2 | 10.10.255.8/30 | B1-R1: 10.10.255.9; B2-R1: 10.10.255.10 |
| HQ router/core | 10.10.255.12/30 | HQ-R1: 10.10.255.13; HQ-CORE-1: 10.10.255.14 |
| B1 router/core | 10.10.31.0/30 | B1-R1: 10.10.31.1; B1-CORE: 10.10.31.2 |
| B2 router/core | 10.10.47.0/30 | B2-R1: 10.10.47.1; B2-CORE: 10.10.47.2 |

## ISP connection
ISP-R1 G0/0 is 203.0.113.1/30 and HQ-R1 G0/0 is 203.0.113.2/30. ISP-R1 Loopback0 is 198.51.100.1/24 for simulated external reachability tests.
