# pfSense Firewall DHCP

## Summary 

In this lab, I configured a pfSense firewall to act as a DHCP server for its LAN adapter.

## Configuring DHCP

I accessed the pfSense browser GUI and navigated to 'DHCP Server' under the Services header. Within the configuration table, I entered:
* Range: 10.0.5.150 - 10.0.5.175
* DNS Server: 10.0.5.5
* Gateway: 10.0.5.2
* Domain: timothy.local

![image](https://user-images.githubusercontent.com/89802481/215346455-4fa8677a-514b-43c6-8ad9-c06a44fbaa1a.png)
![image](https://user-images.githubusercontent.com/89802481/215346492-f4de46db-9100-4bea-aad1-2d04aac03520.png)

## Troubles
Another machine on the LAN, web01, was powered on and not configured at the time of enabling DHCP for the LAN. Because it was unconfigured, it's network configuration settings were set to 'Automatic' by default and automatically received an IP address from the DHCP server. wks01, the only machine which was meant to receive an IP address, received the second IP in the DHCP range because of this. 

Despite many efforts, including releasing the DHCP addresses from both machines, enabling static configuration on web01, and restarting the DHCP service on the firewall, wks01 still receives the same address in the range despite the fact that web01 does not have a DHCP address.

![image](https://user-images.githubusercontent.com/89802481/215346750-e336c3d9-aec5-460c-bf1c-6ebe28f9bd10.png)


