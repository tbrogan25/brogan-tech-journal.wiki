# Linux
## Summary
In this lab, I configured a CentOS Linux machine (dhcp01) by joining it to the 10.0.5.0/25 LAN, setting ad01 as its DNS server, and fw01 as its gateway. I also added the corresponding A and PTR records to the DNS server so other local machines on the domain can access dhcp01 by hostname. 

## Initial Steps for Configuring a New Machine
The following steps are essential for properly configuring a new machine, virtual or physical. 
* Ensure network connectivity
  * Physical connection medium
  * Static or dynamic addressing
  * Correct network configurations (subnet mask, DNS server, etc.)
* Add Hostname
* Add Privileged user (not default admin)
* Add DNS records to DNS server

## CentOS Linux Configuration
### NMTUI
Once dhcp01's network adapter was configured for the LAN, I booted, inputted the default credentials, and used the ```nmtui``` command to continue setup.