# Routing and DMZ

## Summary

In this lab, I configured multiple interconnecting networks with various devices on each: a DMZ, LAN, and WAN.

## Configuring rw01

rw01 stands for "road warrior," as it's an Ubuntu Linux machine on the WAN and will be used to test firewall defenses. After configuring rw01 to have the WAN's gateway, it should be able to access the Internet.

To change the hostname:
   * ```hostnamectl set-hostname [hostname]```

## Configuring Routing on fw01

Within vSphere, I configured three network adapters on the VyOS firewall/router: WAN, DMZ, and LAN. Consequently, routing and NAT will need to occur between them to access the Internet.

Within VyOS, changes are made by entering the working configuration mode, entering commands or changes, then committing them to the active configuration. See the [[VyOS]] article for more information.

The ```configure``` command can be used to enter Configuration Mode from Operational Mode, indicated with a ```#``` instead of the Operational Mode's ```$```. Then commit those changes to the active configuration with ```commit``` and permanently save the change with ```save```. Exit Configuration Mode with ```exit``` to re-enter Operational Mode.

For example, setting the hostname would look like this:
```
configure
set system host-name [hostname]
commit
save
exit
```

Next, I configured each of the three network adapters to a specific network, and added a description to each. 

```
configure
set interfaces ethernet [interface] description [description]
set interfaces ethernet [interface] address [IP/MASK]
commit
save
exit
```

![image](https://user-images.githubusercontent.com/89802481/215352841-aa79bf3f-c7af-4efe-9408-1e5bd4eff78b.png)

Now that the adapters are configured to be on the correct networks, I need to  configure the gateway and DNS server of fw01 to allow Internet access for the WAN. 10.0.17.2 is the WAN's gateway and will also act as the DNS server.

```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit
```

## Configuring web01

web01 is a CentOS 7 Linux web server in the DMZ. Use ```nmtui``` to configure network settings. DMZ systems will have gateways and DNS servers of fw01's DMZ interface. However, even with this configuration, traffic will not be routed to the Internet because fw01 cannot translate the DMZ addresses to WAN addresses!

### NAT and DNS Forwarding on fw01

To translate DMZ packets to the WAN adapter and allow Internet access:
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

Now I can successfully resolve names to IP addresses and access the Internet from the DMZ!

### web01 Apache

Then I installed and configured Apache with the following commands:
```
yum install httpd
systemctl enable httpd
systemctl start httpd
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --add-port=443/tcp --permanent
firewall-cmd --reload
```

The Apache test page will now be accessible on web01. 

## Testing web01 from rw01

Because rw01 is on the WAN, I need to route any traffic with a DMZ destination address to the firewall's WAN interface, not the WAN's gateway and out to the public Internet. A static route will make this possible: anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.129 adapter.

![image](https://user-images.githubusercontent.com/89802481/215354374-f74f1abf-3b85-40e0-a9db-935f49d446bc.png)


## Configuring log01

log01 is a CentOS 7 log server on the DMZ that will receive syslog traffic from fw01 and web01. After configuring network settings with ```nmtui```, install and configure rsyslog:
```
yum install rsyslog
systemctl enable rsyslog
systemctl start rsyslog
firewall-cmd --add-port=514/udp --permanent
firewall-cmd --add-port=514/tcp --permanent
```
The ```/etc/rsyslog.conf``` file needs to be modified to receive syslog messages over TCP and UDP ports 514. Uncomment the below lines and restart the service with ```systemctl restart rsyslog```.

![image](https://user-images.githubusercontent.com/89802481/215354564-ad5328fe-ebc4-4a51-9601-69206c38bc97.png)

## Configure rsyslog client on web01

Install rsyslog on web01 and create the file: ```/etc/rsyslog.d/sec350.conf```, then restart rsyslog. Enter the following lines into sec350.conf:
```
user.notice @172.16.50.5
```
This line indicates that UDP log packets will be sent to the given address, the remote Syslog server.

To test the successful receipt of syslog packets to log01 from web01, listen to the ```/var/log/messages``` file on log01 with:
* ```tail -f /var/log/messages```

Then on web01, write a log to your machine which will in turn be sent to log01 via syslog with:
* ```logger -t test [test message]```

![image](https://user-images.githubusercontent.com/89802481/215354828-b56a0a37-12bf-4e33-8e9f-74edd7e3224d.png)






