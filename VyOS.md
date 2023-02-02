# VyOS

## Summary
VyOS is an open source networking OS based on Debian Linux that includes a free routing platform. It is commonly used as a router and firewall platform. In the lab, VyOS was used for exactly that: a firewall and router. 

VyOS is comprised of both an operational and a configuration mode.
* Operational mode allows for the input of commands to perform system tasks and view the status of services. This is represented in the CLI prompt with a ```$```.
* Configuration mode allows for the modification of system configuration. This is represented in the CLI prompt with a ```#```.

VyOS has three major types of configurations.
* Active/running configuration - current system configuration that's loaded and actively used by VyOS
* Working configuration - the configuration that's being modified while a user is in configuration mode. Only when the ```commit``` command is run will the changes be added to the active configuration
* Saved configuration - the configuration saved to a file using the ```save``` command, which will be loaded upon every boot
---------
* To enter configuration mode and access the working configuration: ```configure```
* To commit changes to the active configuration: ```commit```
* To save changes: ```save```
* To exit configuration mode: ```exit```
---------
## Lab Commands
To set the system hostname of a VyOS machine:
```
configure
set system host-name [hostname]
commit
save
exit
```

To assign IP addresses and descriptions to network adapters:
```
configure
set interfaces ethernet [interface] description [description]
set interfaces ethernet [interface] address [IP/MASK]
commit
save
exit
```

To route traffic to the Internet from the WAN interface:
```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit
```

To translate DMZ packets to the WAN adapter and thus allow Internet access:
```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

To allow DNS forwarding from the DMZ:
```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```

To change a VyOS user password:
```
configure
set system login user [username] authentication plaintext-password [password]
commit
save
```

