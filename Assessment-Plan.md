# Assessment Plan

## Summary
Below is a detailed plan for the class "assessment" in which I will recreate my virtual network infrastructure that is described in detail throughout this course's wiki, without any major outside reference. It includes a Current Network Diagram containing devices, hostnames, IPs, services, and “cabling”.

### Part 1: Firewall
* Create two NICs in vSphere settings: one for the WAN and one for the LAN
* Ensure correct NIC configuration by comparing the NIC MACs in vSphere and terminal to their associated network (WAN: em0 and LAN: em1) (1. Assign Interfaces)
* Assign IPs to each interface/24 (2. Set interface IP address)
  * Remember that WAN interface will have a gateway address but the LAN won't (it is the gateway)
  * Answer 'no' or skip any other questions

**See Part 2**


### Part 2: Workstation
* In vSphere, configure the NIC for the LAN
* Rename: wks01-timothy
  * With "timothy" being real first name
* Create new admin account to replace default 
  * lusrmgr.msc > timothy.brogan-loc
  * 'Member Of' 'Administrators' group
* Set static IP/24 and DNS server/gateway being the firewall LAN interface
* Navigate to firewall's IP in browser, log in, and use fw01-timothy; timothy.local; 8.8.8.8; uncheck "Block private networks from entering via WAN"

**See Part 3**

* Change DNS server to ad01 IP
* Add to domain
* Sign in via local account
* Then add to domain on ad01

** See Part 4**

### Part 3: Server + Domain Controller
* In vSphere, configure the NIC for the LAN
* Set static IP/24 and DNS server/gateway being the firewall LAN interface
* 'Yes' to be discoverable to others on LAN
* ad01-timothy
* Install ADDS: Server Mgr > Add Roles + Features > ADDS
* Promote to domain controller
  * Add a new forest > timothy.local
* Create domain admin account
* DNS records on server for hostname resolving
  * DNS Manager > Forward Lookup Zones > new 'A' records for fw01
  * Reverse Lookup Zone > 10.0.5 network ID > Create PTR records from A records by rechecking box
* ADU&C > Admin account to Domain Admins group (timothy.brogan-adm) and Non-privileged account (timothy.brogan-loc)

**See Part 2**

### Part 4: DHCP
* Config on LAN
* nmtui > input desired creds + hostname
* systemctl restart network
* New user and add to admin group (usermod -aG wheel)
* DNS records on ad01
* Install DHCP service:
  * yum install dhcp
  * nano /etc/dhcp/dhcpd.conf
  * subnet [net address] netmask [netmask] {
    * option routers [gateway];
    * option subnet-mask [mask];
    * option domain-name "[domain name]";
    * option domain-name-servers [ad01];
    * range [lowest IP] [highest IP];
  * }
  * default-lease-time [seconds];
  * max-lease-time [seconds];
* systemctl start/stop/status/enable dhcpd
* firewall-cmd --list-all/--add-service=dhcp --permanent/--reload