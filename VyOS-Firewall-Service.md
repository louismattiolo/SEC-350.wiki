# VyOS Firewall Service

VyOS is an open-source network operating system based on Debian GNU/Linux. It provides a wide range of networking features, including routing, VPN, and firewall capabilities. The firewall service in VyOS is used to filter and control network traffic based on predefined rules, ensuring security and compliance with network policies.

***

## Firewall Zones:

VyOS uses the concept of zones to define trust levels for interfaces. Common zones include:

**LAN**: Trusted internal network.

**WAN**: Untrusted external network (e.g., the internet).

**DMZ**: Semi-trusted network for public-facing services.

***
Common Commands:

**View Firewall Configuration:**

`show firewall`

Displays the current firewall configuration, including zones, rules, and policies.

**Create a Firewall Zone:**


`
set firewall zone LAN default-action drop
set firewall zone LAN interface eth1
`


**Commit and Save Configuration:**

`
commit
save
`

**Apply Firewall to an Interface:**

`set interfaces ethernet eth0 firewall in name WAN-to-LAN`



**Add a rule to allow SSH:**

`
set firewall name LAN-to-WAN rule 10 action accept

set firewall name LAN-to-WAN rule 10 source address 192.168.1.0/24

set firewall name LAN-to-WAN rule 10 destination port 22

set firewall name LAN-to-WAN rule 10 protocol tcp

`

