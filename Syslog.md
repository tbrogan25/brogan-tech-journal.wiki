# Syslog

## Summary
Syslog is a standard for logging messages that can be used for system management, security auditing, and debugging/troubleshooting. Many devices including printers and routers use the syslog standard, which permits the centralized storage of varying types of system logs. Over a network, syslog uses a client-server framework where the server listens for and logs messages coming from clients.

## Syslog Server
On a device that you wish to be a syslog server, syslog needs to be installed and allowed through the firewall:
```
yum install rsyslog
systemctl enable rsyslog
systemctl start rsyslog
firewall-cmd --add-port=514/udp --permanent
firewall-cmd --add-port=514/tcp --permanent
```

Then the /etc/rsyslog.conf file needs to be modified to receive syslog messages over TCP and UDP ports 514. Uncomment the below lines and restart the service with ```systemctl restart rsyslog```.

![image](https://user-images.githubusercontent.com/89802481/215356164-fe907f59-bea9-46ac-9957-8e55aec9dc08.png)

## Syslog Client

On a device that you wish to be a syslog client and therefore send log messages to the server, syslog also needs to be installed and allowed through the firewall with the above commands. Then, a custom ```.conf``` file will need to be created in the ```/etc/rsyslog.d``` directory to determine the external syslog server to communicate with. 

In the lab, for example, I created a file called ```sec350.conf``` and added one line to it:
* ```user.notice @172.16.50.5```


This line indicates that UDP (@) log packets will be sent to the given address, the remote Syslog server.

To test the successful receipt of syslog packets from the client to the server, listen to the ```/var/log/messages``` file on the server with:
* ```tail -f /var/log/messages```

Then on the client, send a syslog message with:
* ```logger -t test [test message]```

