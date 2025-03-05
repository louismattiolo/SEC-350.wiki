## Configuring RIP

Enable RIP routing
```set protocols rip interface <interface>```

Specify the network(s) to share on each router:
```set protocols rip network <network address with CIDR>```

***

## Creating Firewall Zones 

Create a zone and specify its interface

```
set zone-policy zone LAN interface eth2
set zone-policy zone WAN interface eth0
```

Mapping them to their zones
```
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
```

Firewall Rule Creation

Create a firewall with a default action to drop all packets:
```
set firewall name <fw name>
set firewall name <fw name> default-action drop
set firewall name <fw name> enable-default-log
```

Allow established connections back through:

```

set firewall name <fw name> rule 1 action 'accept'
set firewall name <fw name> rule 1 state established 'enable'

```

Example Rule

WORK IN PROGRESS