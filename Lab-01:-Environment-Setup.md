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
  * Manually configure each network adapter's IP address
* Configure the virtual Windows 10 workstation (wks01)
  * Change the computer's hostname
  * Create and log into a new administrative user account
  * Manually configure the computer's IP address
* Connect to the internet by configuring the pfSense firewall through its online console

## Things I Learned