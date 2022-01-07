* Med-Tech Gases Job
    * Problem: Wired mouse does not work on desktop computer, even after switching USB ports and swapping mice
    * First, all to no avail:
        * Boot into safe mode
        * Tried a known-good mouse
        * Tried different USB ports
        * Verified that other devices worked, like the keyboard
    * Encountered a blue screen while booting to safe mode and overall slow performance. Second:
        * Ran Malwarebytes; found nothing
        * "DISM /Online /Cleanup-Image /RestoreHealth" and "sfc /scannow" failed or could not run
    * Lastly, I noticed loud scratching sounds from the computer, alerting me to the possible state of the drive. I confirmed it was a HDD. 
    * I then brought the system back to the shop, knowing that there were more problems than expected. Once there:
        * Encountered more blue screens within fifteen seconds on booting, so went into the registry and removed startup items.
            * HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
            * HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
        * 

* In Windows, holding the Shift key while simultaneously deleting a file or folder permanently deletes it instead of first moving it to the Recycle Bin.

* 