* In this lab, I used Windows PowerShell ISE (x86) to modify an existing PowerShell file that, by default, collected data about a user's running processes, services, and current users to also collect the computer's entire file hierarchy and some information about the hardware and OS of the system. 
* To run the PowerShell program, use Windows Search and type "powershell" until you see the option for "Windows PowerShell ISE (x86)" in the menu, and click on it.
* To set the Execution Policy within PowerShell to allow you to run scripts, you must first:
  * Find your current execution policy; type "Get-ExecutionPolicy" into your command 
    window. 
  * Then, change it to a more lenient execution policy, "Unrestricted", by typing "Set- 
    ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser".
  * Now, you can run scripts.

