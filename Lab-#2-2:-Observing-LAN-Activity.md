* In this lab, I used Wireshark to examine the ping traffic between my workstation, my router, and an external device, as well as their respective MAC addresses.
* Useful instructions:
    * In Ubuntu Linux, open the "Networking" menu in the top-right corner of the screen and choose "Connection Information" option to find the default gateway address.
* Finding the default gateway's address proved difficult as it did not show up after using the "ip addr show" command, but it can be found using the above instructions.
* The Ethernet interface within Wireshark was labeled "Ethernet0"
* I used the "ICMP" filter to find my ping packets.
* To find the MAC addresses within the packets, I first selected a packet, navigated to the middle window, and saw the MAC addresses of the source and destination listed in the second line.