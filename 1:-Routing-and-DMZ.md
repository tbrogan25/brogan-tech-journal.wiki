## Configuring rw01

### Securing the Device
The default account's (champuser) password needs to be changed and a new sudo account (timothy) needs to be created.

* To change the default password:
  * ```passwd```

* To add a new user:
  * ```adduser [username]```

* To add a user to the sudo group:
  * ```usermod -aG wheel [username]```

Accounts:
* champuser
* timothy

### Configuration

* To change the hostname:
   * ```hostnamectl set-hostname [username]```

* To view networking configuration:
  * ```ip a```

rw01 Configuration:
* Hostname: rw01-timothy
* IP Address: 10.0.17.29/24
* Gateway/DNS: 10.0.17.2/24

## Configuring fw01
Within vSphere, I configured three network adapters to the WAN, DMZ, and LAN.

Within VyOS, changes are made by accessing "configure" mode, committed to the running configuration, then saved.
* To enter configuration mode: ```configure```
* To add a change to the running configuration: ```commit```
* To permanently save the change: ```save```
* To exit: ```exit```

### Configuration

* To change fw01 hostname:
  * ```set system host-name [username]```

* To show interfaces and determine whether DHCP is set, enter configuration mode then:
  * ```show interfaces```

I added a description to each firewall's network adapter with its corresponding network. 

* Add description to each adapter:
  * ```set interfaces ethernet [adapter] description [description]```

* Assign IP address to each adapter:
  * ```set interfaces ethernet [adapter] address [address/netmask]```

fw01 Configuration:

![image](https://user-images.githubusercontent.com/89802481/213505063-d9e848b3-7815-4c1a-a69b-3d7920b4820a.png)

* User: vyos
* Pass: Ch@mpl@1n!22

Next, I need to add the WAN's external gateway address to fw01 so it knows how to contact the internet. This address will also be the DNS server.

* ```set protocols static route 0.0.0.0/0 next-hop [gateway address]```
* ```set system name-server 10.0.17.2```

## Configuring web01

This machine is in the DMZ. Use ```nmtui``` to configure network settings.

web01 Configuration:
Hostname: web01-timothy
IP: 172.16.50.3/29
Gateway/DNS: 172.16.50.2/29

I also changed the root password and added a new user account called ```timothy``` to the root group.
* ```useradd [name]``` and ```passwd [name]```

Despite all of our configuration, web01 cannot access the internet because fw01 cannot translate IP addresses from the DMZ.

## Configuring fw01 for NAT

```
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```

![image](https://user-images.githubusercontent.com/89802481/213515699-f5cf88b9-750b-40bc-88e6-9bdf33edc922.png)

Now we can ping from web01 on the DMZ to the external internet because of NAT. 

## Configuring fw01 for DNS Forwarding

The following commands will forward all DNS requests from the DMZ network.

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
```

# Configuring log01

I changed the root user password and created a new sudo account called ```timothy.```

Hostname: log01-timothy
IP: 172.16.50.5/29

I installed the ```httpd``` service and allowed it through the firewall with:
* ```firewall-cmd --permanent --add-service=http```
* ```firewall-cmd --permanent --add-service=https```

Don't forget to reload with ```firewall-cmd --reload```!

Send traffic meant for the DMZ to fw01's WAN adapter.

## Rsyslog on log01
* yum install rsyslog
* systemctl enable;start
* firewall-cmd --add-port=514/tcp --permanent (same with udp)







