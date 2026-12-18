# Network Services

Two servers provide central services for the enterprise network. Both are located in the HQ Servers VLAN.

## Server inventory

| Device | IPv4 address | Services |
|---|---|---|
| HQ-SERVER1 | 10.10.0.226/28 | DHCP, DNS, HTTP, HTTPS |
| HQ-SERVER2 | 10.10.0.227/28 | FTP |

Both servers use 10.10.0.225 as their default gateway and 10.10.0.226 as DNS server.

## DHCP
DHCP is hosted on HQ-SERVER1 and provides dynamic IPv4 configuration to client networks across the sites. DHCP operation and address assignment were tested successfully.

## DNS
DNS is hosted on HQ-SERVER1. The following records were configured and tested:

| DNS name | IPv4 address | Service |
|---|---|---|
| www.nexus.com | 10.10.0.226 | Corporate website |
| nexus.com | 10.10.0.226 | Corporate website |
| dns.nexus.com | 10.10.0.226 | DNS server |
| files.nexus.com | 10.10.0.227 | FTP file server |

## Web services
HQ-SERVER1 hosts the NEXUS corporate website using HTTP and HTTPS. Access to the web content was tested successfully.

## File service
HQ-SERVER2 provides FTP file access. FTP operation was tested successfully.

## Credentials and operational security
Credentials are intentionally excluded from this repository. Store credentials securely and change any default or reused passwords before sharing the project publicly.
