* In this lab, I used the Volatility program to examine the contents (running processes and their respective paths/PIDs along with user password hashes) of a memory dump within a Windows 10 image. 
* To execute the Volatility program in a command-line, one can access the file in File Explorer and type 'cmd' in the taskbar that contains the path.
* Within Volatility: 
     * The 'pslist' command will list all running processes at the time of the capture.
     * The 'cmdline' command will print the paths of each process.
     * The 'hashdump' command will list all of password hashes for each user on the computer.
* To extract a process file from memory using the 'procdump' command, one needs to make a directory for the respective process and then use its PID with the command. You will then receive an executable file to examine. 