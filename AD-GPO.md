# Active Directory GPO

## Summary

In this lab, I

## Active Directory & PowerShell

Create an AD OU in PowerShell:

* ``New-ADOrganizationalUnit -Name "[name]"``

![image](https://user-images.githubusercontent.com/89802481/226406119-a59f3013-a32b-489a-af7a-de76f8bb76ec.png)

Add an AD Computer to an OU in PowerShell: 

> To refrain from using the computer's verbose distinguishedName, pipe the ``Get-ADComputer`` results for the computer's SamAccountName to the ``Move-ADObject`` cmdlet.

distinguishedName:

![image](https://user-images.githubusercontent.com/89802481/226408629-b4eb0bf1-dcfb-4328-9e54-4ee6db7a880d.png)

SamAccountName:

![image](https://user-images.githubusercontent.com/89802481/226408558-990d0c67-1bf5-4c49-a8ee-af45b00d5f5a.png)

* ````



