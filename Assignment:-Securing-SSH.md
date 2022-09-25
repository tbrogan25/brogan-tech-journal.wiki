# Securing SSH

## Summary
In this assignment, I disabled SSH root user access on dhcp01.

## Disabling SSH Root Access
According to [tecmint.com](https://www.tecmint.com/disable-ssh-root-login-in-linux/), the root account is usually the most targeted because of its elevated privileges and thus must have its SSH access disabled. However it must be noted that disabling SSH access for root does not prevent from elevating to root privileges after logging in as a normal user.

* Access the SSH configuration file with a text editor (Vim in this case):

  * ``` vi /etc/ssh/sshd_config```

* Find the PermitRootLogin field within the file and change the value to 'no'

![image](https://user-images.githubusercontent.com/89802481/192170505-ef4532d0-a5c5-48cf-b311-31774c991979.png)

* Then save the file and restart the SSH service (sshd) to apply any changes

  * ```systemctl restart sshd```

Now dhcp01 cannot be accessed remotely via SSH by logging in with root credentials.

## Logic of Blocking SSH Root
The ```/var/log/secure``` file tracks and stores authorization-related messages, such as failed attempts to log in as the root user. The corresponding log is shown below:

![image](https://user-images.githubusercontent.com/89802481/192170690-31f10b00-3cf2-4197-a342-ed9babd0a296.png)

Any SSH logon attempt from a user with a user ID (UID) of less than 1000 will be blocked, explaining ```"uid >= 1000" not met ```. Because the root user's UID is 0 and any other non-root accounts specifically created on the device have UIDs of 1000 or greater, SSH remote access was blocked to the root user and not the personal non-root user accounts.
* To see the UIDs of each user, view the ```/etc/passwd``` file


