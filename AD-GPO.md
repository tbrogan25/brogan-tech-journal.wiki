# Active Directory GPO

## Summary

In this lab, I set up AD OUs, added computers and users to OUs, and deleted OUs in PowerShell. I then used GPO to initiate the deployment of an app.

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

* ``Get-ADComputer [SamAccountName] | Move-ADObject -TargetPath [OU Path]``

![image](https://user-images.githubusercontent.com/89802481/227793467-51b22395-ff56-4cef-9314-29e2e6bd1c8b.png)

Add an AD User to an OU in PowerShell: 

* ``Get-ADUser [username] | Move-ADObject -TargetPath [OU Path]``

Delete an OU in PowerShell:

```
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=timothy,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=timothy,DC=local"
```

##  (Optional) GPO in PowerShell

```New-GPO -Name "Deploy SW" | New-GPLink -Target "OU=Software Deploy,DC=timothy,DC=local"```

```New-GPPackage -Name "Software Installation" -Path "\\mgmt01-timothy\Software\putty-64bit-0.78-installer.msi" -AllowUserInteraction $false -InstallPriority 1 -DependentApplications @() -SupportAppList $false -GPODisplayName "Software Installation" -GPOID "73b8731b-c151-4c0d-90a1-bdabf28d7e09" -Type "Deploy" -IsMachineTarget $true```

## Searching Event Log in PS

``Get-EventLog -LogName System -InstanceId [Event ID]``






