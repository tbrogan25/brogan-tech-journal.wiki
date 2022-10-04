# Assessment Plan

## Summary
Below is a detailed plan for the class "assessment" in which I will recreate the virtual network infrastructure that has been built throughout the course thus far without any major outside reference. It includes a Current Network Diagram containing devices, hostnames, IPs, services, and “cabling”.

## Firewall
* Add two network adapters via vSphere; one for the WAN and one for the LAN
* Compare the adapter's MAC addresses with those listed in the terminal
* Assign IP addresses and related network information to each adapter
* Access the configuration page on a browser to configure the hostname, domain, DNS server, and to allow private IP traffic from the WAN

## DHCP
* Configure network adapter for LAN via vSphere
* Configure IP address, netmask, DNS server, domain, gateway, and hostname with ``nmtui```
* Install DHCP, edit the config file to service the LAN, then start the service and enable it on startup
* Add to firewall then reload the firewall to save any changes

## Server + Domain
* Configure network adapter for LAN via vSphere
* Configure IP address, netmask, DNS server, gateway, and hostname
* With AD DS installed, promote to domain controller
* Create new domain
* Create a Reverse Lookup Zone for the network, followed by A records for the DHCP server and firewall
* Create two user accounts, one domain administrator and one non-privileged account

## Workstation
* Configure network adapter for LAN via vSphere
* Obtain network information via DHCP
* Configure hostname and join domain
* Log-in via non-privileged domain account
* Add A and PTR records on server
* Add ability to receive ping on firewall

## Goals
* Ping every machine from every machine, by both IP and hostname

## Network Diagram
![image](https://user-images.githubusercontent.com/89802481/193728754-6cb3892f-fb15-4387-8d53-3950a532d7ee.png)

