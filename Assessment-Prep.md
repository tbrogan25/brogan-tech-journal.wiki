# Assessment

## Architecture

![image](https://user-images.githubusercontent.com/89802481/222471322-34014e83-997d-4fe0-9b42-fb2bfaa03bb5.png)

* rw01-timothy has been replaced by traveler (Windows 10)
* fw01-timothy has been replaced by edge01 
* web01-timothy has been replaced by nginx
* dhcp (Ubuntu) has been added to the LAN
  * wks01-timothy should receive a DHCP address

| Hostname      | IP / Netmask  |  Description                       |
| ------------- | ------------- | -------------                      | 
| traveler-timothy | 10.0.17.29/24 | Windows 10 on WAN |
| edge01-timothy (eth0)  | 10.0.17.129/24 | VyOS Firewall WAN Adapter |
| edge01-timothy (eth1)  | 172.16.50.2/29 | VyOS Firewall DMZ Adapter |  
| edge01-timothy (eth2)  | 172.16.150.2/24 | VyOS Firewall LAN Adapter |  
| nginx-timothy | 172.16.50.3/29 | CentOS 7 on DMZ  |
| dhcp-timothy | 172.16.50.3/29 | Ubuntu DHCP server on LAN  |    

## Tasks

* Add to correct networks
* **TAKE SNAPSHOT OF ALL NEW MACHINES**

``` ```

### traveler (WAN)

