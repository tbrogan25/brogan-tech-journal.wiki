![image](https://user-images.githubusercontent.com/89802481/215215141-411642fc-b891-4d50-a1eb-1d2598d3cea6.png)

## [ESXi v. vCenter v. vSphere](https://www.nakivo.com/blog/vmware-esxi-vs-vsphere-vs-vcenter-key-differences/#:~:text=vSphere%20is%20an%20industry%2Dlevel,with%20just%20a%20few%20clicks.)
* vSphere is a virtualization platform created for supporting large enterprise environments, such as hundreds of VMs. 
* vCenter is a centralized management platform made to manage the aforementioned vSphere environments all at once, allowing the assignment of custom roles, permissions, users, and new VMs.
* ESXi is a hypervisor, running directly on a physical server, that allows the creation of multiple virtual machines on a single physical host. It does not require a base OS.

Ultimately, an ESXi server provides the vSphere VMs while a vCenter server provides the management capabilities for these VMs, including all student users, roles, and permissions. 

To run the vSphere environment on the cyber.local network, there are two physical ESXi servers: one that hosts vCenter and the other that hosts the virtual networks/machines. Each course has its own virtual WAN hosted on this latter ESXi server.

![image](https://user-images.githubusercontent.com/89802481/215223384-10955f15-063b-4ec0-ba2a-614fa3d5b111.png)

## Roles

vCenter roles are like a "tag" that can be placed on a user or group which contains specific permissions/abilities. These roles will be applied to student users and will control their ability to access certain virtual WANs and VMs.
* [Creating and Applying a vCenter Role within vCenter UI](https://docs.vmware.com/en/VMware-NSX-Advanced-Load-Balancer/21.1.4/Installation_Guide/GUID-3C4A656F-8537-4B2E-91A7-031AC4A5ADC9.html?hWord=N4IghgNiBcIG4GMCmA7ALkgTgAkwewiQGcQBfIA) using an example role with permissions
* [Exporting and Importing Roles from vCenter with PowerCLI](https://greenmountaincyber.com/docs/topics/vmware/vcenter-roles)
* [Assigning Permissions in vCenter Server](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-security/GUID-18071E9A-EED1-4968-8D51-E0B4F526FDA3.html?hWord=N4IghgNiBcIG4GECmA7ALkgTgAgMpbizwE8BnDAW2wCUB7CJUkAXyA)
  * Ex: the 'Virtual machine user' sample role allows a user to read and change virtual machine attributes
  * System Roles: Admin (can edit VM), Read Only (can see but not edit VM), No Access (Cannot access VM)
* [Best Practices for Roles/Permissions](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.security.doc/GUID-FAA074CC-E8C9-4F13-ABCF-6CF7F15F04EE.html)
  * Assign roles to groups, not users
  * Exercise the Principle of Least Privilege: only assign permissions/roles to objects that need them

## SYS-255 vCenter Recreation To-Do
* Add ESXi hosts to vCenter Server
* Configure virtual WAN and virtual machines on ESXi host
* Configure user accounts and permissions for virtual machines





