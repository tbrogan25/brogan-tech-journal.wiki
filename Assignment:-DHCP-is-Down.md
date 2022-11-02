# DHCP is Down

## Summary
In this lab, I configured DHCP on my Windows 2019 Server Core machine for my domain and remotely accessed it via Remote Server Administration Tools (RSAT) from the domain controller.

## Installing DHCP Feature
In Server Manager, select 'Manage,' open the 'Add Roles and Features Wizard,' choose the destination server on which you wish to install DHCP, then navigate to the 'Server Roles' header. Add the 'DHCP Server' Feature.

![image](https://user-images.githubusercontent.com/89802481/199582499-f77df86f-5756-4882-ab04-e8f0791c0962.png)

After the installation, a notification for DHCP's post-configuration will appear. Select 'Complete DHCP configuration.' During this configuration, input the path of an administrative domain user to manage the server.

## Configuring DHCP Server Access

Because the DHCP service is installed on a Windows Server Core machine which uses a CLI, we need to install a remote-configuration feature for easier management. This means we need to install the 'DHCP Server Tools' Feature on the machine we'll be managing from, in this case the domain controller. 

![image](https://user-images.githubusercontent.com/89802481/199586176-dc1e2a4a-b159-4eaa-9074-d04e4019816f.png)

Now I can access the 'DHCP' tool from Server Manager! This is where all of the DHCP configuration will be done. 

![image](https://user-images.githubusercontent.com/89802481/199586439-ab73cf6d-e494-4f05-8b41-f66dcc64fe3f.png)

Right-click 'IPv4' and select 'New Scope,' which opens a wizard where we can configure the DHCP address scope, least time, gateway address, netmask, and domain. 

![image](https://user-images.githubusercontent.com/89802481/199587518-f54204de-4be4-4617-8dcd-43b5c08cf6a4.png)

