* In this lab, I pinged various devices after clearing my ARP cache and then used Wireshark to view the process of requesting and receiving device MAC addresses.
* Useful instructions:
    * To gain access to the Xubuntu VM:
        * Visit https://vcenter01.cyber.local
        * Login with Cyber.local username and password
        * Select Launch Vsphere Client (HTML5)
        * Input the password for the VM itself: Ch@mpl@1n!22
    * The "sudo" command within Linux stands for "superuser do," which allows you to access administrative privileges "without a need to change your identity"
        * Source: https://www.redhat.com/sysadmin/difference-between-sudo-su
* To open an admin command prompt, I:
    * Clicked the circular, blue Xubuntu logo in the top left
    * Chose the 'Terminal Emulator' option
    * Typed "sudo" before a desired command and then entered my password to temporarily gain administrative privileges
* To clear the ARP cache in an Xubuntu system, use the command:
    * "sudo ip neigh flush all"
* To see any ARP packets within Wireshark, use the "arp" filter
* Useful Wireshark info:
    * The "ff:ff:ff:ff:ff:ff" destination MAC address is also known as a broadcast address, which means the packet will be sent to all devices on the LAN
