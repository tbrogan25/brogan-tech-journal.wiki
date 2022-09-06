## Summary 
In this lab, I began to build a small enterprise network by configuring multiple VMWare vSphere virtual machines, including a Windows 10 workstation and pfSense firewall. The firewall provides a connection between the Windows 10 workstation's local-area network and a wide-area network. Note that the provided virtual machines were untouched prior to beginning the lab. 

## Steps
* Configure the virtual pfSense firewall (fw01)
  * Add a second network adapter to the firewall within vSphere's settings and configure both adapters to their corresponding network assignments
    * Select the virtual firewall in the left-side menu
    * Select 'Actions' in the top-right; select 'Edit Settings' from the drop-down menu
    * 'Add New Device' > 'Network Adapter'
    * Ensure the first network adapter is assigned to the WAN ('SYS255-02-WAN')
    * Ensure the second network adapter is assigned to the LAN by selecting it from the 'Browse' drop-down menu ('SYS255-02-LAN-timothy.brogan')
  * Within the firewall, ensure that the network adapters are correctly assigned
    * The network adapters within the firewall shell are configured the same way as in the vSphere settings
    * To ensure their correct configuration, match the adapter MAC addresses within the shell to the ones in the vSphere settings
    * WAN network adapter: em0
    * LAN network adapter: em1
  * Manually configure each network adapter's IP address
    * At the main firewall screen, select '2) Set interface(s) IP address'
    * Choose the WAN interface, specify a 24-bit subnet mask, and the gateway/name server as **10.0.17.2.** Then make the IP address of the interface itself **10.0.17.112.**
    * Choose the LAN interface, specify a 24-bit subnet mask, and the gateway/adapter interface as **10.0.5.2**, as the firewall's LAN interface *is* the gateway for the LAN itself
* Configure the virtual Windows 10 workstation (wks01)
  * Change the computer's hostname (Windows 10 Enterprise 1809)
    * 'Properties' of 'This PC' > 'Change Settings' > 'Change'
    * Hostname: **wks01-timothy.brogan**
  * Create and log into a new administrative user account
    * Open 'lusrmgr.msc' > Add user 'timothy.brogan-loc'
    * Password: S*********12
    * Add to Administrators group via 'Properties' > 'Member Of' > 'Add'
    * Log out and then back in to solidify changes
  * Manually configure the computer's IP address
    * 'Network & Internet settings' > 'Change adapter options' > Right-click on Ethernet adapter > 'Properties' > 'Internet Protocol Version 4 (TCP/IPv4) Properties > 'Use the following IP address' > **10.0.5.100**
    * Gateway is the firewall's LAN interface **10.0.5.2**
* Connect to the internet by configuring the pfSense firewall through its online console
  * Go to '10.0.5.2' in a browser; log in with default credentials
  * User: **admin** Password: **pfsense**
  * Uncheck 'Block private networks from entering via WAN' thus allowing internet access
  * Added to 'timothy.local' domain

## Things I Learned
* Use the '-n' tag in Windows to determine how many ping request packets are sent, or the '-c' tag in the firewall
* Use the '-h' tag in Windows to determine the maximum amount of hops to be used for a tracert command