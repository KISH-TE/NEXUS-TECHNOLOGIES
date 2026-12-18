# IPv4 Addressing Plan

The enterprise address block is 10.10.0.0/16. Subnets are assigned by site and VLAN.

## Head Office

| VLAN | Department / purpose | Network | Prefix | Subnet mask | Gateway |
|---:|---|---|---:|---|---|
| 10 | Engineering | 10.10.0.0 | /25 | 255.255.255.128 | 10.10.0.1 |
| 20 | Administration | 10.10.0.128 | /26 | 255.255.255.192 | 10.10.0.129 |
| 30 | Finance | 10.10.0.192 | /27 | 255.255.255.224 | 10.10.0.193 |
| 40 | Servers | 10.10.0.224 | /28 | 255.255.255.240 | 10.10.0.225 |
| 50 | Management | 10.10.0.240 | /28 | 255.255.255.240 | 10.10.0.241 |
| 60 | Guest | 10.10.1.0 | /26 | 255.255.255.192 | 10.10.1.1 |

## Branch 1

| VLAN | Department / purpose | Network | Prefix | Subnet mask | Gateway |
|---:|---|---|---:|---|---|
| 110 | Sales | 10.10.16.0 | /26 | 255.255.255.192 | 10.10.16.1 |
| 120 | Support | 10.10.16.64 | /27 | 255.255.255.224 | 10.10.16.65 |
| 60 | Guest | 10.10.16.96 | /27 | 255.255.255.224 | 10.10.16.97 |
| 50 | Management | 10.10.16.128 | /28 | 255.255.255.240 | 10.10.16.129 |

## Branch 2

| VLAN | Department / purpose | Network | Prefix | Subnet mask | Gateway |
|---:|---|---|---:|---|---|
| 210 | Operations | 10.10.32.0 | /27 | 255.255.255.224 | 10.10.32.1 |
| 220 | Customer Service | 10.10.32.32 | /27 | 255.255.255.224 | 10.10.32.33 |
| 60 | Guest | 10.10.32.64 | /28 | 255.255.255.240 | 10.10.32.65 |
| 50 | Management | 10.10.32.80 | /28 | 255.255.255.240 | 10.10.32.81 |

## Point-to-point and transit networks

| Link | Network | Address 1 | Address 2 |
|---|---|---|---|
| HQ–B1 | 10.10.255.0/30 | HQ-R1 10.10.255.1 | B1-R1 10.10.255.2 |
| HQ–B2 | 10.10.255.4/30 | HQ-R1 10.10.255.5 | B2-R1 10.10.255.6 |
| B1–B2 | 10.10.255.8/30 | B1-R1 10.10.255.9 | B2-R1 10.10.255.10 |
| HQ router/core | 10.10.255.12/30 | HQ-R1 10.10.255.13 | HQ-CORE-1 10.10.255.14 |
| B1 router/core | 10.10.31.0/30 | B1-R1 10.10.31.1 | B1-CORE 10.10.31.2 |
| B2 router/core | 10.10.47.0/30 | B2-R1 10.10.47.1 | B2-CORE 10.10.47.2 |

## ISP addressing

| Device / interface | Address | Purpose |
|---|---|---|
| ISP-R1 G0/0 | 203.0.113.1/30 | ISP side of HQ WAN |
| HQ-R1 G0/0 | 203.0.113.2/30 | Enterprise edge / NAT outside |
| ISP-R1 Loopback0 | 198.51.100.1/24 | Simulated external test destination |

## Server addressing

| Server | Address | Gateway | DNS |
|---|---|---|---|
| HQ-SERVER1 | 10.10.0.226/28 | 10.10.0.225 | 10.10.0.226 |
| HQ-SERVER2 | 10.10.0.227/28 | 10.10.0.225 | 10.10.0.226 |
