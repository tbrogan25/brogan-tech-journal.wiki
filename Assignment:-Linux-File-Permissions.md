# Linux File Permissions

## Summary
In this lab, I created new users, groups, added users to groups, and modified the permissions of users regarding files and directories in CentOS Linux.

## Commands
### Creating Users, Groups, and Directories
* ```useradd [username]``` creates a new user
* ```passwd [username]``` sets a password for a user
* ```groupadd [group name]``` creates a new group
  * When a new user is created, a new group is created with their name
* ```mkdir [directory name or path]``` creates a new directory

### Adding Users to a Group
- ```usermod -aG [group name] [user name]``` to add users to group

### Permissions
- File perms: ```rwxrwxrwx```
  - ```r``` for read; ```w``` for write; ```x``` for execute
  - First group of letters dictate permissions for "user," or ```u```
  - Second group of letters dictate permissions for "group," or ```g```
  - Third group of letters dictate permissions for "other," or ```o```
- Example of a file where the user that created it has all permissions, the designated group assigned to the file can only read it, and others have no permissions:
  * ```rwxr-----```

### Viewing and Changing Permissions
- ```chmod [initial of category: u; g; o][operand to remove or add permission: +; -][initial of permission type: r; w; x] [dir/file]``` to change privileges
  * Example: to let the designated group assigned to the directory read the ```/accounting``` directory, type:
    * ```chmod g+r /accounting```
- ```chgrp [group that you wish to change to] [directory/file]``` to change group ownership of a directory/file
- ```ls -l``` to see perms of a FILE
- ```ls -ld``` to see perms of a DIRECTORY
- ```ls -l / ```
  - ```/``` is for root directory

### Other
* With root privileges, ```su - [user name]``` to switch to that user