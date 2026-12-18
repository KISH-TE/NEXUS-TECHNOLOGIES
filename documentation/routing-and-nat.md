# Routing and NAT/PAT

## Dynamic routing
OSPFv2 provides dynamic IPv4 route exchange between HQ, Branch 1 and Branch 2. The routed WAN links interconnect the three sites, and each site router connects to its local core switching layer.

WAN networks:
- HQ–B1: 10.10.255.0/30
- HQ–B2: 10.10.255.4/30
- B1–B2: 10.10.255.8/30

Router-to-core transit networks:
- HQ: 10.10.255.12/30
- B1: 10.10.31.0/30
- B2: 10.10.47.0/30

## Default route and ISP
HQ-R1 connects to ISP-R1 over 203.0.113.0/30. ISP-R1 uses 203.0.113.1 and HQ-R1 uses 203.0.113.2. HQ-R1 uses ISP next hop 203.0.113.1 as its default route. ISP-R1 Loopback0 (198.51.100.1/24) is a simulated external test destination.

## NAT/PAT
NAT overload (PAT) is configured on HQ-R1 to translate enterprise private IPv4 traffic to the public-facing address on the ISP link. HQ-R1 G0/0 is the outside interface, and enterprise-facing routed interfaces are configured as NAT inside interfaces.

NAT operation was checked using:

~~~text
show ip nat translations
show ip nat statistics
~~~

Observed dynamic ICMP translations used outside global address 203.0.113.2, confirming translation of private branch traffic.

## Verification
IPv4 connectivity between sites and access to the simulated external test destination were successful. OSPFv2 routing and NAT/PAT operation were confirmed during Packet Tracer testing.

Exact process IDs, interface names and full command configurations should be taken from exported device configurations when added to this repository.
