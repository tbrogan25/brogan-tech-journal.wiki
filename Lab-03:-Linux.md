# Linux
## Summary
In this lab, I configured a CentOS Linux machine (dhcp01) by joining it to the 10.0.5.0/24 LAN, setting ad01 as its DNS server, and fw01 as its gateway. I also added the corresponding A and PTR records to the DNS server so other local machines on the domain can access dhcp01 by hostname. Then I accessed it remotely via wks01 via SSH. 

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
### Nmtui Utility
Once dhcp01's network adapter was configured for the LAN, I booted, inputted the default credentials, and used the ```nmtui``` command to continue setup. Select 'Edit a connection,' select the adapter, and then input the desired credentials. 

![Lab_03_1](https://user-images.githubusercontent.com/89802481/190271741-70ddcf03-db80-45b1-990e-fbaa34683a27.PNG)

Then set the system hostname by navigating back to the main menu, selecting 'Set system hostname,' and inputting the desired name. After exiting the nmtui tool, make sure to type ```systemctl restart network``` to solidify the changes. Exit then log in again to solidify the hostname change.

* IP address: 10.0.5.3/24
* Gateway: 10.0.5.2
* DNS server: 10.0.5.5
* Domain: timothy.local
* Hostname: dhcp01-timothy

### New User in CentOS Linux
* ```useradd [username]```
* ```passwd [username]```
* Type password

### Add to Admin (Wheel) Group
* ```usermod -aG wheel [username]```

Because dhcp01 had been configured to have the timothy.local domain suffix, it could successfully ping other machines on the domain by their unqualified hostnames, even though it technically wasn't on the domain at this point. 

I then added a corresponding A record on ad01 for dhcp01, meaning other domain devices could ping dhcp01 by hostname. 

## Remote Access to dhcp01 via SSH
On wks01, I accessed dhcp01 by using Secure Shell (SS) which comes installed by default with Windows 10. 
* To initiate connection: ```ssh [desired device's hostname]```
Then enter the password, and the desired device's hostname should show on the terminal in the place of the local hostname. 

## Commands
* ```sudo -i``` - used to log-in as root instead of simply using the ```sudo``` header before a command one wishes to run with admin privileges. Be expected to enter corresponding credentials. Only works if the current user is an administrator
* ```pwd``` - shows current directory path. "Print Working Directory"
* ```ls``` - lists contents of current directory
  * ```ls -l``` - lists files with more details such as permissions and dates
* ```cd ..``` - navigates to parent directory based on one's current location within the directory structure
  *```cd ~``` - navigates to the ```\home``` directory which contains the user folders
    * ```cd ~``` > ```ls``` > ```timothy```
* ```man [command name]``` - displays the user manual of a specified command, providing details on command variations
* ```mkdir [new directory name]``` - makes directory 
* ```groups``` - displays the groups that the current user has been assigned to
* ```history``` - displays a list of entered commands on the command-line





