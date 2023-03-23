# SEC-350: Enterprise and Network Security Controls
In this course, I examined network-based threats, whether originating from the Internet or the local LAN, and learned about ways to protect, detect, and defend the enterprise network from such attacks. The relationship between user network policy and securing the network was also explored.
## Topics
* [[1: Routing and DMZ]]
  * [[VyOS]]
  * [[Syslog]]
* [[2.1: Standardizing on Time]]
* [[2.2: Syslog Organization on log01]]
* [[3.1: Segmentation]]
* [[3.2: Wazuh]]
* [[4.1: Network Firewalls]]
* [[5.1: Wazuh WAF]]
* [[6.1: Port Forwarding and Jump Boxes]]
* [[Project 1: OSQuery]]
* [[Assessment Prep]]
* [[9.1: Adhoc VPN with SSH]]

### [[Lecture Notes]]

<!-- ![image](https://user-images.githubusercontent.com/89802481/215350947-fceaf892-9d07-406c-aa86-bf66b327768a.png) -->
![Brogan_SEC350_Diagram_2 drawio](https://user-images.githubusercontent.com/89802481/216841739-e6af0aa0-64f8-4c8d-be42-62f0da40dcfb.png)

| Hostname      | IP / Netmask  |  Description                       |
| ------------- | ------------- | -------------                      | 
| edge01-timothy (eth0)  | 10.0.17.129/24 | VyOS Firewall WAN Adapter |
| traveler-timothy | 10.0.17.29/24 | Windows 10 on WAN |  
| edge01-timothy (eth1)  | 172.16.50.2/29 | VyOS Firewall DMZ Adapter |  
| nginx01-timothy | 172.16.50.3/29 | CentOS 7 on DMZ  |  
| jump-timothy | 172.16.50.4/29 | Ubuntu on DMZ  | 
| log01-timothy (RETIRED) | 172.16.50.5/29 | CentOS 7 on DMZ  |  
| edge01-timothy (eth2)  | 172.16.150.2/24 | VyOS Firewall LAN Adapter |    
| fw-mgmt-timothy (eth0)  | 172.16.150.3/24 | VyOS Firewall LAN Adapter |
| mgmt01-timothy | 172.16.150.10/24 | xubuntu on LAN  | 
| dhcp-timothy | 172.16.150.25/24 | Ubuntu on DMZ  |  
| wks01-timothy | 172.16.150.50/24 | Windows 10 on LAN  |  
| fw-mgmt-timothy (eth1)  | 172.16.200.2/28 | VyOS Firewall MGMT Adapter |
| wazuh-timothy | 172.16.200.10/28 | Ubuntu on MGMT |
| mgmt02-timothy | 172.16.200.11/28 | Windows Server 2016 on MGMT |

| Username | Password | Type | Description | Machine| 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| vyos | * | Local |  | edge01-timothy |
| timothy | * | Local |  | nginx01-timothy |
| timothy / root / champuser | * | Local |  | log01-timothy |
| timothy | * | Local |  | traveler-timothy |
| timothy / champuser | * | Local | 'sudo' group | mgmt01-timothy |
| timothy | * | Local |  | wks01-timothy |
| vyos | * | Local |  | fw-mgmt-timothy |
| timothy / Administrator | * | Local |  | mgmt02-timothy |
| timothy / champuser | * | Local | 'sudo' group | log02-timothy |
| timothy / champuser / root | * | Local | 'sudo' group | wazuh-timothy |
| timothy / champuser / root | * | Local | 'sudo' group | jump-timothy |
| timothy-jump | * | Local | Passwordless; unprivileged | jump-timothy |

| Hostname      | IP / Netmask  |  Description                       |
| ------------- | ------------- | -------------                      | 
| edge01-timothy (eth0)  | 10.0.17.129/24 | VyOS Firewall WAN Adapter |
| traveler-timothy | 10.0.17.29/24 | Windows 10 on WAN |  
| edge01-timothy (eth1)  | 172.16.50.2/29 | VyOS Firewall DMZ Adapter |  
| nginx01-timothy | 172.16.50.3/29 | CentOS 7 on DMZ  |  
| jump-timothy | 172.16.50.4/29 | Ubuntu on DMZ  | 
| edge01-timothy (eth2)  | 172.16.150.2/24 | VyOS Firewall LAN Adapter |    
| fw-mgmt-timothy (eth0)  | 172.16.150.3/24 | VyOS Firewall LAN Adapter |
| mgmt01-timothy | 172.16.150.10/24 | xubuntu on LAN  | 
| dhcp-timothy | 172.16.150.25/24 | Ubuntu on DMZ  |  
| wks01-timothy | 172.16.150.50/24 | Windows 10 on LAN  |  
| fw-mgmt-timothy (eth1)  | 172.16.200.2/28 | VyOS Firewall MGMT Adapter |
| wazuh-timothy | 172.16.200.10/28 | Ubuntu on MGMT |
| mgmt02-timothy | 172.16.200.11/28 | Windows Server 2016 on MGMT |

           