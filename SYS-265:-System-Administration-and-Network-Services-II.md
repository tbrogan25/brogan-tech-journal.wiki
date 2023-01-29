# SYS-265: System Administration & Network Services II
In this course, I engaged with the administration of distributed computing environments via [VMWare vSphere](http://vcenter02.cyber.local). Authentication, Authorization, and Accounting (AAA) systems were covered, with emphasis on using cross-platform authentication. Network services including host based firewalls, DHCP, DNS, Mail, and Web services were covered. Content included Enterprise File Services, Distributed administration of multiple systems, and network monitoring and management tools. 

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
| nmon01-timothy | timothy  | ***  | Local | CentOS 7 |

## Topics
* [[Lab 00: Routing and Windows]]
* [[pfSense Firewall DHCP]]
* [[Network Management with SNMP]]