# MAC OUI and MAC Spoofing

## Summary:
In this lab, I used an OUI Lookup Tool to find the manufacturer of my computer's NIC and then spoofed my MAC address in Kali Linux to have an Atari OUI.

## OUI Lookup
The first half (24 bits) of a MAC address are called its Organizationally Unique Identifier (OUI) which can determine the manufacturer or vendor of the device. I used an [OUI lookup site](https://www.wireshark.org/tools/oui-lookup.html) to find the vendor of my cyber.local machine, which returned "EliteGroup Computer Systems Co., LTD." I also found the vendor of my virtual machine's default gateway, "Juniper Networks." I found its OUI by capturing a ping request within Wireshark. 

## MAC Spoofing
In my Kali virtual machine, I used a built-in tool called ```macchanger``` to change its MAC address.
* ```macchanger -s [interface]``` - shows the selected interface's MAC address
  * ```ip route``` or ```ip addr show``` - shows the name of your device's network interface, in this case ```eth0```

![Brogan_Lab3-2-1](https://user-images.githubusercontent.com/89802481/190456139-8145f248-2b9b-4112-bf6d-b5d4ed85369a.PNG)

* ```sudo macchanger -m [spoofed MAC address] [interface]``` - changes MAC address for specified interface