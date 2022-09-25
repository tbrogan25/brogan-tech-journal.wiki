# DHCP

## Summary
In this lab, I remotely installed and configured DHCP services on dhcp01.timothy.local, my CentOS Linux machine.

## Installing PuTTY
[PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) is a free SSH and Telnet interface that allows remote connection to external devices. I used PuTTY to remotely connect from ad01 to dhcp01 and install DHCP. To install PuTTY, I needed to open Server Manager, navigate to the Local Server tab, then ensure that the 'IE (Internet Explorer) Enhanced Security Configuration' setting was set to 'Off.' This is because we need to access the web to download PuTTY and with this setting turned 'On,' security regulations put in place by default against IE would prevent me from accessing the web.

![image](https://user-images.githubusercontent.com/89802481/192072018-c86136a4-c3f9-4e37-955f-f42b2eb0f044.png)

Opening PuTTY will present a simple GUI that allows the user to input the destination's hostname or IP address, and then save/load the session for future use. This then opens a CLI for access to dhcp01.

## Installing and Configuring DHCP on CentOS Linux
To install DHCP, simply enter ```yum install dhcp``` with ```sudo``` privileges. Then to configure DHCP for a certain subnet, use the vim text editor to open the configuration file with ```vi /etc/dhcp/dhcpd.conf```. 
* To edit the file, type [```i```](https://www.computerhope.com/unix/uvi.htm#syntax)
* To save your changes and exit, press ```Esc``` then type ```ZZ```

To add DHCP services for a subnet, a user must enter the network address and the subnet mask, but can also add options including the gateway, any domain names, DNS server addresses, and the range of IP addresses to be administered.

![image](https://user-images.githubusercontent.com/89802481/192072462-44fe36d1-a85d-4bd4-bc06-9daeb0fa784d.png)

The above screenshot also shows how to set a default and maximum lease time for the assigned IP addresses.

### Managing the DHCP Service
After editing a service's configuration file, the service needs to be restarted before the changes can be implemented. The ```systemctl``` command can be used to do just that:
* To start a service: ```systemctl start [service name]```
* To stop a service: ```systemctl stop [service name]```
* To see the status of a service: ```systemctl status [service name]```

**The service is named dhcpd with the trailing 'd' as it stands for 'daemon,' which means it's a Linux service.**

### Enabling DHCP at Startup
If a service is not configured to run on startup, it will simply not work after a reboot. Do so with the:
```systemctl enable [service name]```
command.

### Configuring the Firewall for DHCP
The firewall must be enabled along with allowing the dhcpd service for a successful DHCP server. After adding the service to the firewall, the firewall needs to be reloaded. To see the firewall's allowed services, simply enter ```firewall-cmd --list-all```.
* To add dhcpd to the firewall: ```firewall-cmd --add-service=dhcp --permanent```
  * Without the ```--permanent``` tag, these settings would be reset upon reboot
* To reload the firewall: '''firewall-cmd --reload'''
Then 'dhcpd' should appear in the firewall's service list.

## DHCP in Use
wks01 was then configured to use DHCP with the first IP in the scope, 10.0.5.100, of which was no different than its statically configured IP address.
* To access the DHCP log file on the DHCP server, view the ```/var/log/messages``` file followed by ```grep``` to search for your dynamically-assigned device's hostname, as it will show the offer, request, and acknowledgment process of leasing an IP. 
* To release a device's current DHCP-assigned IP, use ```ipconfig /release``` and then ```ipconfig /renew``` to renew one.
* Port 67 is used on DHCP servers to send and receive DHCP packets while Port 68 is used by clients.

## DHCP Exploration with Wireshark
* All DHCP packets sent from the client (Discover or Request packets) have the 'Message type' field of 'Boot Request.' For all DHCP packets sent from the server, the field has a value of 'Boot Reply.'
* The source IP address of packets sourced from a potential DHCP client during the D.O.R.A. packet transaction process is always 0.0.0.0 because "[the client hasn't received verification from the server that it's okay to start using the address offered.](https://learn.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics?source=recommendations)" 
* The destination IP address of packets sourced from a potential DHCP client is always 255.255.255.255 because after a client's Discover broadcast, "[more than one DHCP server may have responded and may be holding a reservation for an Offer made to the client. This lets those other DHCP servers know they can release their offered addresses and return them to their available pools](https://learn.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics?source=recommendations)."


## Commands
The pipe, or ```|```, is used in between commands to take the output or result from the first command on the left side of the pipe and provide it for the command on the right side of the pipe to use. 
  * For example, to search within a file: ```cat [file path] | grep [string to search for]```

## Troubles
I accidentally configured ad01 to have a dynamic IP address via DHCP instead of wks01. I wasn't paying attention. I noticed because it had the IP of 10.0.5.101 and not 10.0.5.100.
- Tried using PuTTY to see changes but couldn't access dhcp01. I then pinged but still didn't work via hostname. I knew something was wrong with DNS. Checked DNS records, all were fine.
- Realized ad01 was not pointing to its loopback address as a DNS server and thus could not access its own  records for other machines
- Then DHCP would not assign the lowest IP in its scope because of those misconfigured machines. 
> If the client has previously had a DHCP assigned IP address and it is restarted, the client will specifically request the previously leased IP address in a special DHCPREQUEST packet. [here](https://learn.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics?source=recommendations)
- I attempted to wait for the lease time to run out (12 hours), delete the contents of the configuration file and try again, release and renew wks01's IP, but all did not work.
- I finally uninstalled and reinstalled the DHCP service, reconfigured it, and then found success.