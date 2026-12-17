# Router-Switch-Basic-Config-Lab
Cisco router and switch setup from a blank configuration, with device access settings and ping verification.

# Cisco Router and Switch Basic Configuration

Physical hardware lab: configured a Cisco C8200L router and C9200L
switch from a blank state, then verified connectivity from two PCs.

**Skills:** Cisco IOS, IPv4 addressing, switch management (SVI),
device access configuration, connectivity testing

## Topology
```mermaid
graph TD
  R[Router G0/0/1<br>192.168.14.100] --- S[Switch VLAN 1<br>192.168.14.200]
  S --- P1[PC1<br>192.168.14.1]
  S --- P2[PC2<br>192.168.14.2]
```

## Addressing (192.168.14.0/24)
| Device | Interface | IP address     | Default gateway |
|--------|-----------|----------------|-----------------|
| Router | G0/0/1    | 192.168.14.100 | N/A             |
| Switch | VLAN 1    | 192.168.14.200 | 192.168.14.100  |
| PC1    | Ethernet  | 192.168.14.1   | 192.168.14.100  |
| PC2    | Ethernet  | 192.168.14.2   | 192.168.14.100  |

## What Was Configured
- Hostnames and interface descriptions
- Console and remote (VTY) login with idle timeouts
- Local user account and hashed enable secret
- Security warning banner
- Switch management IP and default gateway

## Ping Tests
| From | To     | Result      |
|------|--------|-------------|
| PC1  | Switch | 4/4 replies |
| PC1  | Router | 4/4 replies |
| PC2  | Switch | 4/4 replies |
| PC2  | Router | 4/4 replies |
| PC1  | PC2    | 4/4 replies |
