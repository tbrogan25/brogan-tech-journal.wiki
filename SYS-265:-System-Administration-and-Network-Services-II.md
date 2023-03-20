# SYS-265: System Administration & Network Services II
In this course, I engaged with the administration of distributed computing environments via [VMWare vSphere](http://vcenter02.cyber.local). Authentication, Authorization, and Accounting (AAA) systems were covered, with emphasis on using cross-platform authentication. Network services including host based firewalls, DHCP, DNS, Mail, and Web services were covered. Content included Enterprise File Services, Distributed administration of multiple systems, and network monitoring and management tools. 

## Topics
* [[Routing and Windows]]
* [[pfSense Firewall DHCP]]
* [[Network Management with SNMP]]
* [[Cacti on nmon01]]
* [[Docker]]
* [[Docker Project]]
* [[Git and Linux SSH Script]]
* [[Automation with Ansible]]
* [[DFS]]
* [[HDFS]]
* [[AD GPO]]

![image](https://user-images.githubusercontent.com/89802481/212734382-127c8c97-6636-48da-b567-8fbe02099e78.png)

| Hostname      | IP / Netmask  |  Description                       |
| ------------- | ------------- | -------------                      | 
| fw01-timothy  | 10.0.5.2/24 (LAN), 10.0.17.117/24 (WAN)| pfSense firewall, DHCP server, SNMP server |          
| ad01-timothy  | 10.0.5.5/24   | Server Core/Domain Controller, SNMP server |
| mgmt01-timothy| 10.0.5.10/24  | Server 2019, Remotely manages ad01, nmon01, web01 |
| nmon01-timothy (RETIRED) | 10.0.5.11/24 | CentOS 7 SNMP client |
| docker01-timothy (RETIRED) | 10.0.5.12/24 | Ubuntu Docker system |
| dfs01-timothy | 10.0.5.11/24 | Windows Server Core 2019 |
| dfs02-timothy | 10.0.5.12/24 | Windows Server Core 2019 |
| controller-timothy | 10.0.5.90/24 | Ubuntu |
| ansible01-timothy | 10.0.5.91/24 | CentOS 7 |
| ansible02-timothy | 10.0.5.92/24 | Rocky Linux |
| wks01-timothy | 10.0.5.151/24 | Windows 10 Workstation, DHCP client |
| web01-timothy (RETIRED)| 10.0.5.200/24 | CentOS 7 SNMP server |


| Username | Password | Type | Description | Machine| 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| admin | pfsense | Local |  | fw01-timothy |
| timothy.brogan-loc | *  | Local  | In disuse as wks01 is on domain | wks01-timothy |
| timothy\timothy.brogan | * | Domain | Basic privileges | |
| timothy\timothy.brogan-adm | * | Domain | Admin privileges, 'Domain Admins' group | web01-timothy, mgmt01-timothy |
| timothy\administrator | *! | Domain  | Admin privileges, 'Domain Admins' group | ad01-timothy |
| timothy (RETIRED) | * | Local | Basic privileges | web01-timothy |
| timothy / root (RETIRED) | * | Local | Basic privileges | nmon01-timothy |
| timothy / root /champuser (RETIRED) | * | Local | 'sudo' group | docker01-timothy |
| timothy / deployer / root | * | Local | 'sudo' group | controller-timothy |
| deployer / root | * | Local | 'wheel' group | ansible01-timothy |
| deployer / root | * | Local | 'wheel' group | ansible02-timothy |
| administrator | * | Local | Admin privileges | dfs01-timothy |
| administrator | * | Local | Admin privileges | dfs02-timothy |
