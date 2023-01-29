# Network Management with SNMP

## Summary 

In this lab, I configured nmon01 to be an SNMP client to monitor network resources for ad01, web01, and fw01, all of which are SNMP agents and will respond with system information when queried by nmon01. The agents will only respond to queries if the correct 'community string' is presented, a type of authentication. 

## SNMP Agent on fw01

fw01 will be an SNMP agent that responds to queries made my the SNMP client, nmon01. Access the pfSense GUI and under Services, navigate to SNMP. Enable the SNMP service on the LAN to listen on port 161 and enter the community string.

![image](https://user-images.githubusercontent.com/89802481/215347803-79d2c434-5da1-4aa5-a237-8ea9518790f8.png)

## SNMP Agent on web01 

On web01, a CentOS 7 machine, the SNMP service needs to be installed with:
* ```yum install net-snmp-utils net-snmp```

Then we need to edit the SNMP config file, ```/etc/snmp/snmpd.conf```. I made a backup of the original file with ```cp snmpd.conf snmpd_backup.conf```. To prevent future error, make sure the two files have the same contents with ```diff snmpd.conf snmpd_backup.conf```.

Now with a backup created, the original can be safely edited. To remove the contents of the file, I used ```truncate -s 0 snmpd.conf``` to reduce the file size to 0 bytes. Then, using a text editor, I entered the following into the configuration file:
```
com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
```

Then I enabled and started the SNMP service with ```systemctl```, allowed UDP port 161 through the firewall with ```firewall-cmd --add-port=161/udp --permanent```.

## SNMP Agent on ad01

I installed the SNMP Service Feature on ad01 via Server Manager, then installed the 'SNMP Tools' Remote Server Administration Feature on mgmt01 so I can remotely manage SNMP on ad01.

SNMP does not initially work on ad01, though; it needs to be allowed through the firewall. I initiated a remote PowerShell connection to ad01 with ```Enter-PSSession ad01-timothy```.

![image](https://user-images.githubusercontent.com/89802481/215348849-2d1c608d-79cb-4e3a-be44-b55e1e12847b.png)

I then changed the firewall rule by enabling the "Remote Event Log Management" firewall group with:
* ```Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True```

Now ad01 can successfully have a remote Computer Management session.

![image](https://user-images.githubusercontent.com/89802481/215348982-bf535ea2-8d91-4675-a8dc-c062f59b2017.png)

Within Computer Management on ad01, navigate to Services and Applications > Services, and find the SNMP service. Within its properties, add the community string under the Security tab then restart the service.

![image](https://user-images.githubusercontent.com/89802481/215349413-a2980602-3f13-484d-b33f-6a63e4519564.png)

## SNMP Client on nmon01

Install SNMP on nmon01 with:
* ```yum install net-snmp-utils```

And query the SNMP agents for system information with:
* ```snmpwalk -Os -c [community string] -v2c [hostname] system```

![image](https://user-images.githubusercontent.com/89802481/215349500-aefc061a-aaf2-4fd4-a591-59875d8461cb.png)

## Capturing SNMP Packets on an SNMP Agent
To see a description of packet contents on a certain port or network interface, the ```tcpdump``` command can be used. We can view the cleartext community string provided by the SNMP client to an agent if we use ```tcpdump``` to listen on port 161 and print contents of 10 packets in ASCII format:
* ```tcpdump -i [interface] port 161 -c10 AAA```

![image](https://user-images.githubusercontent.com/89802481/215349689-02d00dc6-3388-41a8-942b-45a8643c811a.png)

## Commands
* If experiencing trouble with the nano text editor during an SSH or remote CLI session, use the following command to fix:
  * ```export TERM=linux```
