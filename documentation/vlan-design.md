# VLAN Design

VLANs separate user groups, guest access, server resources and management traffic. Each site uses its own IPv4 subnet for each VLAN.

## Head Office

| VLAN ID | Name / purpose | IPv4 subnet | Gateway |
|---:|---|---|---|
| 10 | Engineering | 10.10.0.0/25 | 10.10.0.1 |
| 20 | Administration | 10.10.0.128/26 | 10.10.0.129 |
| 30 | Finance | 10.10.0.192/27 | 10.10.0.193 |
| 40 | Servers | 10.10.0.224/28 | 10.10.0.225 |
| 50 | Management | 10.10.0.240/28 | 10.10.0.241 |
| 60 | Guest | 10.10.1.0/26 | 10.10.1.1 |

## Branch 1

| VLAN ID | Name / purpose | IPv4 subnet | Gateway |
|---:|---|---|---|
| 110 | Sales | 10.10.16.0/26 | 10.10.16.1 |
| 120 | Support | 10.10.16.64/27 | 10.10.16.65 |
| 60 | Guest | 10.10.16.96/27 | 10.10.16.97 |
| 50 | Management | 10.10.16.128/28 | 10.10.16.129 |

## Branch 2

| VLAN ID | Name / purpose | IPv4 subnet | Gateway |
|---:|---|---|---|
| 210 | Operations | 10.10.32.0/27 | 10.10.32.1 |
| 220 | Customer Service | 10.10.32.32/27 | 10.10.32.33 |
| 60 | Guest | 10.10.32.64/28 | 10.10.32.65 |
| 50 | Management | 10.10.32.80/28 | 10.10.32.81 |

## Switching approach
Core and access switches provide VLAN-based segmentation. Trunk links carry the VLANs required between switching layers, while end-device access ports are assigned to their relevant VLANs. Refer to the saved Packet Tracer topology and exported switch configurations for exact port assignments.

VLAN IDs 50 and 60 are reused at different sites. Their IPv4 subnets are site-specific and non-overlapping.
