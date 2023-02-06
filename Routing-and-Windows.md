# Routing and Windows

## Summary 

In this lab, I built a (virtual) small enterprise network by configuring multiple VMWare vSphere virtual machines, such as a Windows 10 workstation, pfSense firewall, Windows Server Core and Server 2019 machine. I installed and configured an Active Directory domain on which the workstations are joined, with the Windows Server Core machine being the domain controller. The firewall is the gateway between the Windows 10 workstation's local-area network and a wide-area network. ThLog in to vSphere with cyber.local credentials at [vcenter02.cyber.local](https://vcenter02.cyber.local/). Note that the provided virtual machines were untouched prior to beginning the lab.

![image](https://user-images.githubusercontent.com/89802481/212734382-127c8c97-6636-48da-b567-8fbe02099e78.png)

| Hostname      | IP / Netmask  |  Description                       |
| ------------- | ------------- | -------------                      | 
| fw01-timothy  | 10.0.5.2/24 (LAN), 10.0.17.117/24 (WAN)   | pfSense firewall                   |
| ad01-timothy  | 10.0.5.5/24   | Server Core/Domain Controller      |
| mgmt01-timothy| 10.0.5.10/24  | Server 2019; Remotely manages ad01 |
| wks01-timothy | 10.0.5.100/24 | Windows 10 Workstation             |

| Machine | Username   | Password | Type | Description | 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| fw01-timothy  | admin  | pfsense  | Local |  |
| wks01-timothy | timothy.brogan-loc  | ***  | Local | |
| wks01-timothy | timothy\timothy.brogan  | ***  | Domain | Basic privileges |
| ad01-timothy | timothy\administrator  | ***  | Domain | |
| mgmt01-timothy | timothy\timothy.brogan-adm  | ***  | Domain | Member of 'Domain Admins' group|

### To-Do on New Machine:
* vSphere Adapter
* New local administrator
* Change default/root passwords
* Network Config
  * IP Address/Netmask
  * Gateway
  * DNS Server
* Hostname
* Join domain (if applicable)
* DNS Records on DC

## pfSense Firewall

The firewall needs two network adapters to access both the WAN and LAN. A second adapter can be added  via vSphere settings. Ensure that one adapter is configured for the WAN and the other for the LAN, as shown below.

![image](https://user-images.githubusercontent.com/89802481/212729238-92ba06c2-39d7-44f1-b394-1464737e2fed.png)

### Adapters

For the WAN, the upstream gateway address is 10.0.17.2. When asked about using HTTP for the webConfigurator protocol, select yes, as this protocol determines how to access the firewall via a browser.

![image](https://user-images.githubusercontent.com/89802481/212731776-e91e051c-248f-4a1e-a0f6-66a70bab3090.png)

We are also not using DHCP or IPv6 on the firewall so these prompts can be denied.

![image](https://user-images.githubusercontent.com/89802481/212731996-a52386f7-8500-4291-b45f-6f8877ed857c.png)

To finalize the configuration, firewall settings need to be accessed through a browser. But before we can do that, a client workstation needs to be configured with a working browser.

On the Windows 10 workstation, I created a new local administrator account within Local Users and Groups, then configured its network settings for the LAN.

In a browser, I navigated to ```https://10.0.5.2``` to finish configuring the firewall, where I set its hostname, added to it to my domain, set its DNS to be 8.8.8.8, and unblocked private networks from accessing the firewall as our virtual WAN is a private network.

![image](https://user-images.githubusercontent.com/89802481/213949529-33a9905b-ed4c-4c6c-b3b5-e3d81f0b5a4e.png)

## Server Core

To configure the server's network settings, I used the ```sconfig``` menu and set the machine's IP address, subnet mask, gateway and nameserver addresses, and hostname. Because this machine will be our LAN's Domain Controller and DNS server, it needs to have Active Directory Domain Services installed. I invoked PowerShell with ```powershell``` and installed ADDS with:
* ```Install-WindowsFeature AD-Domain-Services -IncludeManagementTools```

Then to create a new forest (which is the highest level container in AD and can contain multiple domains), I used:
* ```Install-ADDSForest -DomainName timothy.local```

After installation, I was automatically logged in as a domain administrator (```timothy\administrator```) because local administrator accounts are suppressed on Domain Controllers.

## Server 2019 

I also used ```sconfig``` to configure this machine and add it to the timothy.local domain. This machine will be used to remotely manage ad01 because it utilizes a GUI in contrast to ad01's CLI. Because of this, the corresponding AD Features need to be installed. 

![image](https://user-images.githubusercontent.com/89802481/213950227-14c4db3e-8eac-4ce4-ac6f-fc69c43fee7c.png)

Then under the ```All Servers``` section on the left of Server Manager, I added ad01-timothy to be managed. 

Within ```Active Directory Users and Computers```, both domain accounts were created with the ```-adm``` account joining the Domain Admins group. Within the ```DNS``` menu, I created a new Reverse Lookup Zone for the 10.0.5.0 network and then added all A and PTR records for the existing machines on the LAN. 

![image](https://user-images.githubusercontent.com/89802481/213950584-2be28294-8307-49b1-b415-8053473564b6.png)

## Windows 10 Workstation

To join wks01-timothy to the domain, I need to change it's DNS server address to the Domain Controller. Then add the machine to the domain via System and Security and Control Panel. 

![image](https://user-images.githubusercontent.com/89802481/213950860-4caee084-ea5f-4cbf-9aba-ad705d66df6c.png)

## Important Commands

* ```Get-ADComputer -Filter *``` to view all domain computer information
* ```Get-ADUser -filter 'Name -like "*tim*" -Properties MemberOf``` to view all domain user accounts containing a specific string
* ```Get-DNSClientServerAddress``` to view the domain's DNS server address
* ```Get-DNSServerResourceRecord -ZoneName timothy.local -ComputerName ad01-timothy -RRType A``` to view all of the domain's DNS A records
* ```Get-DNSServerResourceRecord -ZoneName '5.0.10.in-addr.arpa' -ComputerName ad01-timothy -RRType Ptr``` to view all of the domain's DNS PTR records
* ```Test-NetConnection [external site] -TraceRoute -Hops [# of Hops]``` as an alternative to ```tracert```