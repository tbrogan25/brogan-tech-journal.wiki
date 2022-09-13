# DNS and ADDS Role
## Summary
In this lab, I used Active Directory Domain Services to configure both a DNS server and domain controller on a Windows Server 2019 machine which will service the virtual 10.0.5.0/24 network. 

**Setting up a DNS server on a LAN is necessary to resolve local device IP addresses to their hostnames, meaning I don't have to remember each local machine's IP address.** 

## Windows Server 2019 (ad01) 
I first configured the server's network adapter to be on the LAN and then booted to the server to configure the network settings.

* IP Address:  10.0.5.5/24
* Gateway/name server: 10.0.5.2 (fw01)

### Installing Active Directory Domain Services (ADDS)
**ADDS** - Stores information about users and devices on the network, and utilizes domain controllers to give network users access to permitted resources anywhere on the network through a single logon process
* On the server, I opened Server Manager
* From the Manage menu, select Add Roles and Features
* Check the Active Directory Domain Services box
* Follow the defaults until a required restart

### Promote ad01 to Domain Controller
**Domain controller** - has power over and stores credentials for domain user accounts via ADDS and acts as a DNS server, meaning it also stores DNS records
* A Post-deployment Configuration notification will appear after the restart; click 'Promote this server to a domain controller'
* Add a new forest called timothy.local, the name of our domain
* Enter a DSRM password which will be used to recover Active Directory in the case of a disaster

**A DNS error appeared because I set a .local domain as the top-level domain (TLD), which are usually domains like .com, .gov, .edu, .net, etc. However, this setting will be kept because the .local domain is an internal one.**

* After the installation and reboot, I was logged in as the domain administrator with credentials stored in Active Directory instead of the local administrator.

**Domain name: timothy.local**

### Log-in Credentials

* **User: TIMOTHY/Administrator**

* **Pass: t*********20**

## DNS Configuration on ad01
After promoting ad01 to a domain controller, ad01's DNS server points to itself (127.0.0.1), meaning DNS queries not handled locally are sent to fw01 which will use its own DNS server. But to access local machines by hostname instead of IP address, I need to create DNS records on the server to resolve the hostnames to their respective IP addresses.
* Open DNS Manager from Server Manager's Tools menu
* Find my domain's directory under Forward Lookup Zones. An A record (resolves hostnames to IP addresses) already existed for ad01, meaning anyone using ad01 as a DNS server could ping ad01 by hostname
* Create a new host in this directory for fw01 by inputting its hostname and IP address. Then create an associated PTR record (resolves IP addresses to hostnames) for an inverse query
**However, I could not get a hostname from an IP address without creating a reverse lookup zone**

### Reverse DNS
I can add a reverse primary lookup for all IP addresses in the network.
* Add a new zone with the network ID of 10.0.5
* Create new PTR records from the A records of fw01 and ad01 by unchecking, checking, then applying the same checkbox mentioned earlier

## Creating Domain Users on ad01
**Domain accounts are available on every system in a domain.** So on ad01, I created a named domain admin and a named non-privileged account.
* Open Active Directory Users and Computers from Server Manager's Tools menu, then add the users
* Only add the admin account to Domain Admins group

### Domain Admin Log-in Credentials

**User: timothy.brogan-adm (on domain: timothy.brogan-adm.timothy.local**

**Pass: t*********20**

### Non-privileged Account Log-in Credentials

**User: timothy.brogan**

**Pass: t*********20**

## Joining wks01 to timothy.local
wks01's DNS server needs to be changed to ads01 (10.0.5.5) to utilize the new DNS records. Anytime a new system joins a domain, it needs to point to the domain's specific DNS server. Before joining the domain, wks01 can ping fw01 and ad01 by IP address and fully-qualified domain name, but not hostname. 
**When communicating with a host by specifying its FQDN, the DNS server successfully resolves that hostname to its IP address. However, I cannot communicate with a device via its simple unqualified hostname because wks01 is not joined to the domain and it doesn't have a DNS suffix (timothy.local).
  * **For more clarification, the domain-less wks01 (wks01-timothy.brogan-loc) uses ad01 as its DNS server. It can communicate with fw01 via its FQDN because that's the name that the DNS server resolved its IP address to. But it cannot communicate with fw01 via it's unqualified hostname (fw01-timothy) until wks01 is joined to the same domain, where they will have the same domain suffixes.**










nslookup


























## Setup
* Configure the Windows Server 2019 machine (ad01) 
  * Ensure network adapter is on the LAN via vSphere settings
  * Password: t********20
  * IP: **10.0.5.5/24**
  * Gateway: **10.0.5.2** (fw01 LAN adapter)
  * DNS: **10.0.5.2** (fw01 LAN adapter)
  * Hostname: ad01-timothy
  * **Domain controllers need a strong password and a static IP!**
* Install Active Directory Domain Services (ADDS) on server
  * *ADDS* - Stores information about users and devices on the network, and utilizes domain controllers to give network users access to permitted resources anywhere on the network through a single logon process
* Promote server to domain controller
  * Domain controller stores credentials for domain user accounts as well as a DNS server, meaning it also stores DNS records
  * Add a new forest **(?)** with the root **domain name**: **timothy.local**
  * Directory Services Restore Mode (DSRM) (Used to recover directory in case of disaster): t*********20
  * Although both accounts are called 'Administrator,' Domain Admins have power over items within an AD domain, whereas Local Admins have power over items within the singular installed OS and not within AD. 
* Configure DNS server on Windows Server
  * DNS server address points to the Windows Server itself (127.0.0.1) instead of firewall
  * Any names that need to be resolved which have addresses outside of the LAN get sent to the firewall 
  * But the server cannot resolve local device names to IP addresses without a specified DNS record (cannot ping 'fw01-timothy.local' only its IP)
  * 


## Things I Learned