### DNS and ADDS Role
## Summary
In this lab, I configured both a DNS server and domain controller on a Windows Server 2019 machine. Setting up a DNS server will remove the need for me to remember the IP addresses of machines I will commonly communicate with.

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