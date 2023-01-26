## Change Port of Apache
Apache web servers listen by default on port 80 for HTTP requests; client browsers also assume port 80 or 443 when accessing a web server. However some web applications use different ports, so it's necessary to know how to change the default web server port. 

On CentOS, the Apache server configuration file is located at ```/etc/httpd/conf/httpd.conf```. Edit the file with a text editor and add a port of your choosing under the ```Listen``` header using the following syntax: ```Listen [port]```. In this example, I replaced port 80 with port 8008.

![image](https://user-images.githubusercontent.com/89802481/214384738-ac1fe6a0-a243-4ecf-bb3f-73667a91b2e5.png)

With this new configuration, I cannot access my web page from a browser because my browser assumes HTTP servers use port 80. Don't forget to save the changes with ```systemctl restart httpd```.

I added the port to my firewall with: ```firewall-cmd --permanent --add-port=8008/tcp``` CHANGE PICTURE


## Miscellaneous Commands
* ```[command] | less``` to print a command output one line at a time