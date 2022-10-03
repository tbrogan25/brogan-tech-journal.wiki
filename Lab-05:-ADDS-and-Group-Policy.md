# ADDS and Group Policy

## Summary
In this lab, I created an Organizational Unit (OU) in the timothy.local domain and a group policy that enforces various settings, then applied the settings to specific permutations of groups and computers within different child OUs.

## Creating an OU
In Active Directory Users and Computers, an OU can be created in the 'root' directory of a domain. Within OUs, users, groups, and other domain objects can be added and created inside. I created an OU called SYS255 with three child OUs called Accounts, Computers, and Groups, then created three users within the Accounts OU. I then added wks01 to the Computers OU and added two users to a custom-made group within the Groups OU.
* Manage the amount of members in a group by navigating to the Members tab within Properties

## Creating Group Policy Objects
In Group Policy Management, the AD hierarchy can be viewed and policies can be created regarding these OUs and objects.
* Right click an OU and select 'Create a GPO in this domain, and Link it here...'
* Objects that are affected by a GPO can be configured in the Security Filtering section
  * Authenticated Users group is added by default with read permissions, which we don't want to affect with our GPO.
  * However, Group Policy requires that each account has read access to the GPOs, which is why the Authenticated Users group is added
  * We remove the group from the Security Filtering section and add the Domain Computers group instead
  * Under the Delegation tab > Advanced > Deny 'Apply Group Policy'

What a GPO actually does can be determined by right-clicking > Edit, to open Group Policy Management Editor.
* Because we want to apply our policy of removing the Recycle Bin icon for users and not computers, we will navigate to the User Configuration directory
  * User Configuration > Policies > Administrative Templates > Desktop > Enable the 'Remove Recycle Bin icon from desktop' 

## Commands
* ```gpupdate /force``` - forces any GPO changes to take effect
* ```gpresult /scope computer /r``` - displays the current GPO configurations for a given device or user account



