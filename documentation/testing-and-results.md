# Testing and Results

The following results reflect Packet Tracer tests reported as successful during project implementation.

| No. | Test area | Verification approach | Result |
|---:|---|---|---|
| 1 | Local IPv4 connectivity | Ping between devices at a site | PASS |
| 2 | Inter-VLAN routing | Ping between permitted VLAN networks | PASS |
| 3 | HQ–Branch 1 connectivity | End-to-end IPv4 ping | PASS |
| 4 | HQ–Branch 2 connectivity | End-to-end IPv4 ping | PASS |
| 5 | Branch 1–Branch 2 connectivity | End-to-end IPv4 ping | PASS |
| 6 | OSPFv2 | Verify learned routes and reachability | PASS |
| 7 | DHCP | Confirm clients receive IPv4 settings | PASS |
| 8 | DNS | Resolve configured NEXUS hostnames | PASS |
| 9 | HTTP/HTTPS | Open corporate website from clients | PASS |
| 10 | FTP | Access file service on HQ-SERVER2 | PASS |
| 11 | NAT/PAT | Inspect translations and NAT statistics on HQ-R1 | PASS |

## Useful verification commands

~~~text
show ip interface brief
show ip route
show ip ospf neighbor
show vlan brief
show interfaces trunk
show ip nat translations
show ip nat statistics
~~~

On client PCs, use ipconfig, ping and DNS lookup tools available in Packet Tracer. Test the website using the configured NEXUS domain names and test FTP against the file server.

## Scope and limitations
- The project verification recorded here is for IPv4.
- IPv6 was not completed and is not listed as passed.
- Exact security policy and device-hardening configuration should be checked against the final saved configurations before being represented as tested.
- Results describe the Packet Tracer simulation, not a production deployment.
