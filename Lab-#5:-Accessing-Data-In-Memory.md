* In this lab, I used the Volatility program to examine the contents (running processes and their respective paths/PIDs along with user password hashes) of a memory dump within a Windows 10 image. 
* To execute the Volatility program in a command-line, one can access the file in File Explorer and type 'cmd' in the taskbar that contains the path.
* Within Volatility: 
     * The 'pslist' command will list all running processes at the time of the capture.
     * The 'cmdline' command will l