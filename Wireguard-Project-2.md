# Installing and configuring wireguard on jump and traveler 

## Firewall Config

edge02:
```
set firewall name WAN-to-DMZ rule 500 action accept
set firewall name WAN-to-DMZ rule 500 description "Allow WG from WAN to jump on DMZ"
set firewall name WAN-to-DMZ rule 500 destination port 51820
set firewall name WAN-to-DMZ rule 500 protocol udp
```
edge02:
```
set nat destination rule 500 description 'WG to jump'
set nat destination rule 500 destination port '51820'
set nat destination rule 500 inbound-interface 'eth0'
set nat destination rule 500 protocol 'udp'
set nat destination rule 500 translation address '172.16.50.4'
set nat destination rule 500 translation port '51820'
```

## Server Config

Install Wireguard server
```
sudo apt update
sudo apt install wireguard -y
```

Create key pairs and enable IP forwarding
```
sudo -i
cd /etc/wireguard/
umask 077; wg genkey | tee privatekey | wg pubkey > publickey
sysctl -w net.ipv4.ip_forward=1
```
> Now you need to copy over your public key and send it to your client. I SSH'd into the client to copy over the key

Modify configuration file `` nano wg0.conf ``
```
[Interface]
Address = 10.0.17.57
ListenPort = 51820
PrivateKey = <PASTE SERVER PRIVATE KEY FROM LAST STEP>
SaveConfig = true
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE

[Peer]
PublicKey = <PASTE CLIENT PUB KEY LATER>
AllowedIPs = 10.124.200.100/32
Endpoint = 10.0.17.57:51820
```

Now go to the client computer (travler) and install wireguard ``wireguard.com/install``

* Click dropdown arrow next to "Add Tunnel" in GUI and select "Add empty tunnel". This will automatically create a keypair.
* Copy public key and paste into the wg0.conf file on the server. 
 * Paste the following
```
[Interface]
PrivateKey = <CLIENT PRIVATE KEY, GENERATED AUTOMATICALLY>
ListenPort = 51820
Address = 10.124.200.100/24

[Peer]
PublicKey = <PASTE SERVER PUB KEY>
AllowedIPs = 10.124.200.2/32, 172.16.200.11/32
Endpoint = 10.0.17.57:51820
PersistentKeepalive = 60
```

**Now start the server**
```
wg-quick up wg0
```

Open RDP and connect to 172.16.200.11