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

## Machines

### traveler (Windows 10)
- vCenter WAN
- Snapshot
- Static IP (Network and Internet settings)
- Hostname: 
  - Settings > System > About > 'Rename this PC'
- Traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address
  - set up nginx then come back
  - **TEST BEFORE AND AFTER FIREWALL UP**
  - ``curl http://172.16.50.3/29``
- Traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
  - .

### edge01 vyOS Firewall
- Don't forget vCenter adapters
- Snapshot
```
hostnamectl set-hostname [hostname]
set interfaces ethernet eth0 address '10.0.17.129/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'TIMOTHY-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'TIMOTHY-LAN'
set system name-server '10.0.17.2'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```

### nginx01 (Ubuntu)
- vCenter DMZ
- Snapshot
- Static IP netplan
  - ``sudo nano /etc/netplan/00-installer-config.yaml``
```
network:
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 172.16.50.3/29
      nameservers:
        addresses: [8.8.8.8]
      routes:
        - to: default
          via: 172.16.50.2
  version: 2
```
  - ``netplan apply``

- Nginx web server 
```
sudo apt update
sudo apt install nginx
```

### dhcp01 (Ubuntu)
- vCenter LAN
- Snapshot
- Static IP netplan
  - .
  - ``netplan apply``

- DHCP server
```
sudo apt install isc-dhcp-server
sudo nano /etc/dhcp/dhcpd.conf 
```
```
subnet 172.16.150.0 netmask 255.255.255.0 {
  range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
  option domain-name-servers 8.8.8.8;
}
```
```
sudo systemctl restart isc-dhcp-server.service
```
- Automatic IP address in wks01 Windows 10


