# Server Core and Remote Administrator Tools

## Summary
In this lab, I configured a Windows 2019 Server Core machine to act as a file server for my domain and remotely accessed it via Remote Server Administration Tools (RSAT) from the domain controller.

## Configuring the File Server (fs01)
I used the ```sconfig``` command to configure the server's network settings, including IP address, netmask, gateway address, domain, hostname, DNS server, etc. A restart is necessary after changing the hostname and before joining the domain. Now the machine can be accessed via domain accounts!

### RSAT
Remote Server Administration Tools must be installed on a given workstation if one wishes to access other machines *from* that workstation. Keep in mind that RSAT is a Feature within Server Manager. Then within RSAT, I added the File Services Tools and within that, I added the File Server Resource Manager Tools. 

### Adding Server Access to Server Manager
A new server can be added and thus managed via Server Manager by right-clicking 'All Servers' on the left-hand column, choosing 'Add Servers,' and inputting the name and IP of the desired server.

### Security Group
I then created a new Global security group called Sales-Users in the Groups OU and added Alice to the group.

### Roles on the File Server
On fs01, I added the File and Storage Services Role > File and iSCI services > File Server & File Server Resource Manager.

### Firewall
On fs01, I needed to open the firewall before I could remotely manage the server. 
* ```netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes```

Now I could connect to fs01 from Server Manager > Files and Storage Services on ad02 by right-clicking and choosing File Server Resource Manager.

## Creating a File Share
In Server Manager, navigate to the Files and Storage Services header, then to the Shares subheader. Right-click and choose 'New Share,' then 'SMB Share - Quick,' then the desired server and configure its name, description and path. The local and remote paths are different. 

* Local: C:\Shares\Sales
* Remote: \\fs01-timothy\Sales

The last step is configuring permissions, which is only the Sales-Users group. 

## Map File Share to Lettered Drive
To map a drive to a file share, a GPO must be made in an OU, in this case the SYS255 OU. Make sure it's in a parent OU of the users or groups that you wish to affect.
* User Configuration > Preferences > Windows Settings > Drive Maps 
* Right-click Drive Maps, select New > Mapped Drive 
* Set the location (path), drive letter
* Navigate to the 'Common' Tab, select 'Item-level targeting,' then click the 'Targeting' button
* Within the Targeting Editor, select 'New Item,' then choose 'Security Group' and input the desired group. 
Now a specific group has been applied to this mapped drive!

