# Environment Setup
## Summary 
In this lab, I began to build a (virtual) small enterprise network by configuring multiple VMWare vSphere virtual machines, including a Windows 10 workstation and pfSense firewall. The firewall is the gateway between the Windows 10 workstation's local-area network and a wide-area network. Log in to vSphere with cyber.local credentials at [vcenter02.cyber.local](https://vcenter02.cyber.local/). Note that the provided virtual machines were untouched prior to beginning the lab. 

![Capture](https://user-images.githubusercontent.com/89802481/190270994-15452757-d12c-4289-af35-5b092d941d82.PNG)

## pfSense Firewall
Within the vSphere settings, I added two network adapters to the firewall (fw01) with one servicing the LAN and the other servicing the WAN. Then within the firewall, I ensured both adapters were assigned to the correct network by comparing the MAC addresses in the shell to the ones in the vSphere settings. Next, I manually configured each network adapter's IP address within the firewall shell.

### Log-in Credentials

* **User: admin**

* **Pass: pfsense**

### Adapter Configurations

* WAN interface
  * IP address: 10.0.17.112/24
  * Gateway/name server: 10.0.17.2
* LAN interface
  * IP address: 10.0.5.2/24
  * Gateway/name server: 10.0.5.2
    * The firewall's LAN interface *is* the gateway for the LAN itself

## Windows 10 Workstation
I then configured the virtual Windows 10 workstation (wks01) on the LAN by creating a personalized hostname and a new administrative user account, then manually configuring the workstation's IP address.

### Change hostname (Windows 10 Enterprise 1809)

  * 'Properties' of 'This PC' > 'Change Settings' > 'Change'
  * Hostname: **wks01-timothy.brogan**

### Create new admin user account

  * Open 'lusrmgr.msc' to add a new local user and configure username and password
  * Add to Administrators group via 'Properties' > 'Member Of' > 'Add'
  * Log out and then back in to apply changes
  * Manually configure the computer's IP address
    * IP address: 10.0.5.100/24
    * Gateway: 10.0.5.2 (fw01)

  ### Log-in Credentials

  * **User: timothy.brogan-loc**

  * **Pass: S*********12**

## Windows 10 Internet Access
To connect to the internet, I needed to configure fw01 through its online console. Here, I added a hostname, domain, and DNS server address along with unchecking 'Block private networks from entering via WAN' to allow internet access

### fw01 Configuration

  * **Hostname: fw01-timothy**

  * **Domain: timothy.local**

  * **DNS server address: 8.8.8.8**

## Commands
* **ping** - sends packets to another host in an attempt to determine a connection

  ``` ping -n [number] [destination IP address/name] ``` - determines how many ping request packets to send in Windows

  ``` ping -c [number] [destination IP address/name] ``` - determines how many ping request packets to send in the pfSense firewall

* **ipconfig** - displays the system's current IP address, subnet mask, and default gateway
* **tracert** - traces and displays the details of each hop between the host and a specified destination

  ``` tracert -h [number] [destination IP address/name] ``` - determines the maximum amount of hops to make the route with

* **whoami** - Windows command that shows the current logged-in user's username
* **hostname** - Windows command that shows the system's full name
