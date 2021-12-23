* When a Windows system is stuck in an "update-loop," in which the system continues to display a spinning update wheel even after manually rebooting it, one can examine the drive's file system and navigate to, within the root directory, "Windows" > "SoftwareDistribution" and delete all of the contents within to break out of the loop.

* eMMC stands for "Embedded MultiMediaCard," which is a flash memory storage-medium found in phones and cheap laptops, soldered to the motherboard. They are typically not as fast as SSDs as they tend to have fewer memory gates, meaning same speed but unequal volume. Useful for budget and home PCs.

* To access the Windows Advanced Startup Options easily, either hold shift and hit "Restart," or navigate to Settings > Update & Security > Recovery > Restart now.   
    * www.lifewire.com/how-to-access-advanced-startup-options-in-windows-10-or-8-2626229

* To fix the temporary user creation/error in Windows, run:
    * sfc /scannow 
    * DISM /Online /Cleanup-Image /RestoreHealth 
    * chkdsk /r 
* If the system now logs into the correct user account instead of a temporary user, you can delete the remaining temporary users in File Explorer.