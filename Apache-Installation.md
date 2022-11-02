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

## Linux Domain Join

The ```realmd``` service needs to be installed before joining a Linux system to a Windows domain. Use the following commands to install and then join:
* ```sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd```
 * ```realm join --user=[your-domain-admin-username]@[yourdomain.local] [yourdomain.local] realm list``` aka ```realm join --user=timothy-brogan-adm@timothy.local timothy.local realm list```

Now I could SSH to the machine using a domain user:
* ```ssh alice@timothy.local@web01-timothy```

And the machine would appear under Computers in Active Directory Users and Computers. 

![image](https://user-images.githubusercontent.com/89802481/199596711-a5912ec2-7db9-4e14-b0d4-9658f5f4b8f3.png)





