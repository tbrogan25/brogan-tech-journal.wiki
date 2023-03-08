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
| dhcp-timothy | 172.16.150.25/24 | Ubuntu DHCP server on LAN  |    

## Machines
-----------------------------------------------------------------------------------------------------

### traveler (Windows 10)
#### Basics
- vCenter WAN
- Snapshot
- Static IP (Network and Internet settings)
#### Admin User
https://pureinfotech.com/create-new-user-account-powershell-windows-10/#:~:text=Create%20new%20local%20user%20account%20from%20PowerShell,-To%20create%20a&text=Search%20for%20PowerShell%2C%20right%2Dclick,the%20Run%20as%20administrator%20option.&text=Type%20the%20password%20for%20the%20new%20Windows%2010%20account%20and%20press%20Enter.&text=In%20the%20command%2C%20change%20NEW_ACCOUNT_NAME,for%20the%20user's%20full%20name.
#### Hostname
  - Settings > System > About > 'Rename this PC'
- Traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address
  - set up nginx then come back
  - **TEST BEFORE AND AFTER FIREWALL UP**
  - ``curl http://172.16.50.3/29``
#### SSH 
- SSH passwordless access to "timothy" user on jump on the DMZ.
```
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\[public_key_name].pub| ssh 10.0.17.129 "cat >> .ssh/authorized_keys"
ssh timothy@10.0.17.129
```

-----------------------------------------------------------------------------------------------------

### edge01 vyOS Firewall
- Don't forget vCenter adapters
  - Net adapter 1: WAN
  - Net adapter 2: DMZ
  - Net adapter 3: LAN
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

-----------------------------------------------------------------------------------------------------

### nginx01 (Ubuntu)
#### Basics
- vCenter DMZ
- Snapshot
#### Sudo User
  - ``adduser [username]``
  - ``usermod -aG sudo [username]``
  - ``passwd [username]``
#### Hostname
- Edit the ``/etc/hostname`` file
#### Static Netplan
  - ``ip link`` to check adapter name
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


#### Nginx web server 
```
sudo apt update
sudo apt install nginx
```
* Edit ``/var/www/html/[default_file].html`` file with custom web page
```
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```
#### Wazuh
```
curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='Linux' dpkg -i ./wazuh-agent-4.3.10.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

-----------------------------------------------------------------------------------------------------

### dhcp01 (Ubuntu)
#### Basics
- vCenter LAN
- Snapshot
#### Sudo User
  - ``adduser [username]``
  - ``usermod -aG sudo [username]``
  - ``passwd [username]``
#### Hostname
- Edit the ``/etc/hostname`` file
#### Static Netplan
  - ``ip link`` to check adapter name
  - ``sudo nano /etc/netplan/00-installer-config.yaml``
```
network:
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 172.16.150.25/24
      nameservers:
        addresses: [8.8.8.8]
      routes:
        - to: default
          via: 172.16.150.2
  version: 2
```
  - ``netplan apply``

#### DHCP server
```
sudo apt install isc-dhcp-server
sudo nano /etc/dhcp/dhcpd.conf 
```
* Edit the ``/etc/dhcp/dhcpd.conf`` file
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

#### Wazuh
```
curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='Linux' dpkg -i ./wazuh-agent-4.3.10.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

