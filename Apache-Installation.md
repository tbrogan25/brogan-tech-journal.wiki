# Apache Installation

## Summary
In this lab, I configured an Apache web server on web01 by installing and configuring the httpd service then joining it to the timothy.local domain. 

## Apache Installation & HTTP and HTTPS Configuration
I connected to web01 via SSH after disabling root SSH access. To use SSH on PowerShell, use the ```ssh [username]@[hostname]``` format, in this case ```ssh timothy@web01-timothy```. 

I then installed Apache on the server by using the ```yum install httpd``` command and then allowed the HTTP and HTTPS services/ports on the firewall and reloaded it via the following commands:
* ```firewall-cmd --add-service=http --permanent```
* ```firewall-cmd --add-service=https --permanent``` 
* ```firewall-cmd --reload```

Then I enabled and started the httpd service with:
* ```systemctl enable httpd```
* ```systemctl start httpd```

## Configuring a Website

Now the default Apache 'Testing' page can be accessed by typing ```web01-timothy``` into a web browser. To replace this file or page, which is stored in ```/etc/httpd/conf.d/welcome.conf```, I used the ```rm [file path]``` to delete it and used the ```touch index.html``` command to add a new HTML homepage. 

I then installed PHP via ```yum install -y php``` and used the ```touch``` command to create a for-loop in PHP within the new ```var/www/html/index.php``` file.

![image](https://user-images.githubusercontent.com/89802481/199594642-1ebdc7f4-c23e-4b5a-ae22-de0e8a432558.png)
