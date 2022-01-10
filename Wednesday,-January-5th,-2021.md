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
        * Ran the Holy Triumvirate of Commands (sfc, DISM, chkdsk) and cloned to SSD, then ran the Triumvirate again
        * Encountered more blue screens within fifteen seconds of booting, so went into the registry as well as Task Manager and removed startup items.
            * HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
            * HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
        * Attempted to install Windows updates, which did nothing.
        * Attempted to uninstall mouse drivers, update them, and manually download new drivers from Lenovo Support.
        * Attempted to perform multiple in-place upgrades with different Windows 10 versions, which all failed.
        * Attempted to reset Windows as well as uninstalling past updates to no avail.
        * Swapped memory sticks, causing system to not boot.

* In Windows, holding the Shift key while simultaneously deleting a file or folder permanently deletes it instead of first moving it to the Recycle Bin.

* Windows.old folders are found in the root directory after upgrading from one version of Windows to another and contains all the files and data from the previous Windows installation, which can be safely deleted as long as you don't want to revert back to that version of Windows.