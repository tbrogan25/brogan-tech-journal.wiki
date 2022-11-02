## Linux Domain Join 

The ```realmd``` service needs to be installed before joining a Linux system to a Windows domain. Use the following commands to install and then join:
* ```sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd```
 * ```realm join --user=[your-domain-admin-username]@[yourdomain.local] [yourdomain.local] realm list``` aka ```realm join --user=timothy-brogan-adm@timothy.local timothy.local realm list```

Now I could SSH to the machine using a domain user:
* ```ssh alice@timothy.local@web01-timothy```

And the machine would appear under Computers in Active Directory Users and Computers. 

![image](https://user-images.githubusercontent.com/89802481/199596711-a5912ec2-7db9-4e14-b0d4-9658f5f4b8f3.png)