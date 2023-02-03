**DevOps Team Goal**: Shifting the cyber.local vCenter functionality to the Leahy Center
  1. Create and demo a working vCenter model similar to SYS-255 from scratch
     * [[Research vCenter Access Control, Permissions, and Roles/Accounts]]
       * https://docs.vmware.com/
     * [[NAS for DevTest Environment]]  
     * [[Environment Checklist]]
       
* Questions for Erik:
  * What is a summary of the vCenter architecture? Multiple VMs for each ESXi machine?
     * ESXi Hypervisor on two NUCs; One hosts vCenter Server
     * Synology NAS
       * ISO folder for ISOs of all VM types (xubuntu, CentOS, Windows, etc.) and vCenter ISO for installation
       * BASEVM folder for all configured/snapshotted student VMs (based on the ISOs) that will be cloned (where all config files and virtual disks go)
     * Virtual AD Windows server (made from Server base VM) that manages ESXi hosts, vCenter server, Synology NAS, etc.
  * How does the vCenter server work? Where is it physically, an ESXi host?
  * How does DevTest environment differ from final environment?
  * Estimated final environment: How many VMs?
  * Network map: Why do the subnets exist? For what purpose?

* Cyber.local Documentation: https://greenmountaincyber.com/docs/projects/rangecontrol/getting-started/
  * Re: Building the vCenter environment and learning how to use the modules



