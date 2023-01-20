## Simple CentOS Web Server
On CentOS, I installed the HTTP service with ```yum install httpd``` then allowed it through the device's firewall. The two following commands can both allow the service:

* ```firewall-cmd --permanent --add-port=80/tcp```
* ```firewall-cmd --permament --add-service=httpd``` 

I usually allow the service through the firewall by specifying its name instead of its port number but both have the same effect. Then I reload it with ```firewall-cmd --reload```.

To query the port, use:

* ```firewall-cmd --query-port=80/tcp```

Then enable and start the service with:

* ```systemctl enable httpd```
* ```systemctl start httpd```

To see if the server's test page is running from the command line, I can use the ```curl``` command to display its contents. The tool transfers data from or to a server. So to transfer data from the server to our command line, I would use:
* ```curl http://[server IP address] | grep "working properly"```

