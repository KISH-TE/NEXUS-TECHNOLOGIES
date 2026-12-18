# Network Security and Management

This document records confirmed security-related design elements without assuming features that have not been checked against the final device configurations.

## Segmentation
Departmental, guest, server and management traffic is separated into VLANs and distinct IPv4 subnets. This provides a foundation for applying access restrictions and limiting unnecessary Layer 2 broadcast traffic.

## Management networks
- HQ: VLAN 50 — 10.10.0.240/28
- Branch 1: VLAN 50 — 10.10.16.128/28
- Branch 2: VLAN 50 — 10.10.32.80/28

## Edge translation
NAT/PAT is configured on HQ-R1 for enterprise IPv4 traffic leaving through the ISP-facing interface. NAT is an address-translation mechanism and should not be treated as a replacement for a firewall.

## Configuration handling
- Do not publish passwords, shared secrets or private credentials.
- Review exported configurations and remove sensitive values before committing them.
- Use strong, unique device and service credentials.
- Keep management access limited to authorized administrators.

## Configuration evidence
Detailed ACL, SSH, port-security and other device-hardening settings should only be documented as implemented after reviewing the final saved router and switch configurations. This avoids overstating the security controls present in the Packet Tracer build.
