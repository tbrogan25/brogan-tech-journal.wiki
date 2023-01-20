## Simple CentOS Web Server
On CentOS, I installed the HTTP service with ```yum install httpd``` then allowed it through the device's firewall with ```firewall-cmd --permanent --add-port=80/tcp```. 

I usually allow the service through the firewall by specifying its name instead of its port number with ```firewall-cmd --permament --add-service=httpd``` but they have the same effect.