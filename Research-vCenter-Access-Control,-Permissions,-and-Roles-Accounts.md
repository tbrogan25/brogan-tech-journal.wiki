[ESXi v. vCenter v. vSphere](https://www.nakivo.com/blog/vmware-esxi-vs-vsphere-vs-vcenter-key-differences/#:~:text=vSphere%20is%20an%20industry%2Dlevel,with%20just%20a%20few%20clicks.)
* vSphere is a virtualization platform created for supporting large enterprise environments, such as hundreds of VMs. 
* vCenter is a centralized management platform made to manage the aforementioned vSphere environments all at once, allowing the assignment of custom roles, permissions, users, and new VMs.
* ESXi is a hypervisor, running directly on a physical server, that allows the creation of multiple virtual machines on a single physical host. It does not require a base OS.

Ultimately, an ESXi server provides the vSphere VMs while a vCenter server provides the management capabilities for these VMs. 

To run the vSphere environment on the cyber.local network, there are two physical ESXi servers: one that hosts vCenter and the other that hosts the virtual networks/machines. Each course has its own virtual WAN hosted on this latter ESXi server.
