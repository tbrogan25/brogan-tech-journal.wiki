# Securing SSH

## Summary
In this assignment, I disabled SSH root user access on dhcp01.

## Disabling SSH Root Access
According to [tecmint.com](https://www.tecmint.com/disable-ssh-root-login-in-linux/), the root account is usually the most targeted because of its elevated privileges and thus must have its SSH access disabled. However it must be noted that disabling SSH access for root does not prevent from elevating to root privileges after logging in as a normal user.

* Access the SSH configuration file with a text editor (Vim in this case):

``` vi /etc/ssh/sshd_config```

* Find the PermitRootLogin field within the file and change the value to 'no'

![image](https://user-images.githubusercontent.com/89802481/192170505-ef4532d0-a5c5-48cf-b311-31774c991979.png)

* Then save the file and restart the SSH service (sshd) to cement any changes
