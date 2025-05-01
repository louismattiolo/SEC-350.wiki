The goal of this lab is to install the wazuh agent on the LAN and MGMT based Windows system.

## Installing AD on Windows Server
***

We can easily install AD on the computer using Powershell commands. 
mgmt02:
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName “<YOURDOMAIN>”
$pw = Read-Host -Prompt 'Password' -AsSecureString 
New-ADUser -Name <YOURADMINNAME> -AccountPassword $pw -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members <YOURADMINNAME>
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkId “<ypuripaddress” -ReplicationScope “Domain”
Add-DnsServerPrimaryZone -NetworkId “<youripaddress> -ReplicationScope “Domain”
```

## Firewall Rules

MGMT-to-LAN:
```
action accept
 description "Active Directory"
 destination {
     address 172.16.200.11
     port 53,88,135,137-138,389,445,464,636,3268-3269,49152-65535
 }
 protocol tcp_udp
```
LAN-to-MGMT
```
action accept
 description "Active Directory"
 protocol tcp_udp
 source {
     address 172.16.200.11
     port 53,88,135,137-138,389,445,464,636,3268-3269,49152-65535
 }
```