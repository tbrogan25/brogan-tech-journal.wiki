### Problem
**Mac mini is slow.** Device took several minutes to boot and many more to respond after any user input. Basically unusable.
### My process
* Determined if the device had a spinning hard drive
  * In my experience, slow devices are frequently caused by failing HDDs. I laid my hand upon the top of the device and felt mechanical whirring, confirming my suspicions. I further confirmed this by inputting the device's serial number and viewing its specifications on [Everymac.com](https://everymac.com/systems/apple/mac_mini/specs/mac-mini-core-i5-2.6-late-2014-specs.html).
* Gathered some materials for the operation:
  * Samsung 870 EVO 500GB SATA 2.5" SSD
  * USB to SATA 2.5" Adapter
  * Multiple USB drives containing installers for macOS Catalina and High Sierra
> Because the Mac mini was too slow to use, I used a [MacBook Pro 13-inch M1 (2020)](https://everymac.com/systems/apple/macbook_pro/specs/macbook-pro-m1-8-core-13-2020-specs.html) for any preparatory work.
* Installed macOS Monterey on the unused Samsung SSD
  * Booted into [macOS Recovery](https://support.apple.com/guide/mac-help/macos-recovery-a-mac-apple-silicon-mchl82829c17/12.0/mac/12.0#mchl5abfbb29) on the MacBook by shutting down the device then holding the power button until “Loading startup options” appeared.
  * Formatted the SSD in Disk Utility by choosing the [APFS file system](https://support.apple.com/guide/disk-utility/file-system-formats-dsku19ed921c/mac) and the [GUID Partition Map](https://support.apple.com/guide/disk-utility/partition-schemes-dsku1c614201/mac).
  * Monterey installed overnight, and in the morning, the MacBook showed its normal log-in screen. (Remember this fact.) 
  * Before beginning the data migration to the SSD, I decided to boot to it for good measure. The SSD appeared as a bootable startup disk but would not let me boot. Upon further inspection of the drive's root directory, I found that there was no data within the 'Users' folder. I then realized that after the macOS Monterey installation had finished, there had been none of the typical user-creation or OS-configuration screens; it just booted to the MacBook. This made me think that leaving the installation to complete overnight had been the cause, that the MacBook had gone to sleep and canceled the necessary OS-configuration screens.
* I attempted many things to install macOS Monterey onto the SSD with potential problem-causers being the SSD, the Monterey installer in Recovery, and the MacBook itself:
  * Tried to install macOS Monterey using Recovery a few more times, making sure to watch the ending stages of the install so I could attempt to catch the OS-configuration screen. I noticed that during the countdown, it would hang around "Less than a minute remaining" for much more than a minute. Then it would attempt to restart, fail, then reboot to the MacBook. This told me that the screen wasn't appearing in the first place.
  * I installed an available system update to the MacBook. I tried the Recovery installation once more which still didn't work. I decided to see if changing the drive's formatting settings would allow it to install.
  * Different formatting options for the SSD including file systems and partition maps. However I could not even begin the Monterey install with these settings and I then learned that these were incompatible for Monterey (refer to the above links). I then focused on the SSD itself as the potential problem.
  * I tried to install macOS Monterey on another external HDD which also did not work, telling me that the drive was not the issue. I now suspected issues with installing Monterey via Recovery.
  * I downloaded the macOS Monterey installer from the App Store on the MacBook to do a manual OS install, which exhibited the same behavior as the above installs and then failed.
  * I tried to download older versions of macOS installers along with using the aforementioned macOS USB installers, which all failed. I later learned that I cannot install macOS operating systems on an Apple Silicon M1 or even an external drive that are **older than Big Sur, and if the Apple Silicon M1 came with Monterey, you cannot even download Big Sur.** So this means I couldn't install any operating system earlier than Monterey on the MacBook or any other drive.
  * But then why did the Monterey installations fail from the MacBook? If you can't install earlier operating systems, you should still be able to install the native OS, right? Apparently not. On M1 Apple Silicon Macs, you cannot install operating systems onto non-OEM Apple drives and because the SSD was a Samsung drive, it couldn't install. The MacBook's specifications were preventing me from installing Monterey onto the SSD. 
  * Now I needed an Intel-based Apple device and the only other device that was available to me was the slow Mac mini. This means I had to install Monterey onto the SSD via the Mac mini instead of the MacBook because **it was an Intel-based Mac and it didn't matter whether the SSD was an Apple OEM or not.**
  * I plugged the SSD into the Mac mini with the USB-to-SATA adapter, booted into macOS Recovery using Option + Shift + R (cite) due to it being Intel-based, and successfully installed it on the drive.
* I began Migration Assistant while booted to the SSD and chose to move the Mac mini's data to the SSD. 
  * However before this whole process began, I failed to acknowledge how much data was on the Mac mini's HDD before choosing a 500GB SSD for the clone. Unfortunately it turned out to be over 500GB of data.
  * We ordered a Samsung 870 EVO 1TB SATA 2.5" SSD and then restarted the Migration Assistant transfer which was successful.
* Disassembled the Mac mini to replace the HDD with the SSD only to be stopped because I was missing a specific tool that was necessary for disassembly. We ordered the part and successfully replaced the drive.
* Attached the HDD to the Mac mini via the USB-to-SATA adapter and migrated its data to the main drive, which was now the SSD. The performance is now notably better and the response-time is much faster, booting up in roughly ten seconds.
### Things I Learned
* [Cannot install to non-OEM Apple drives from an Apple Silicon M1 Mac or without a non-OEM internal drive.](https://discussions.apple.com/thread/253296956)
  * The Mac mini with the new non-OEM SSD may not be able to install macOS Ventura when it releases if it keeps these specifications
  * To potentially fix this, I can plug the old Apple HDD into the Mac, boot to it, download the Ventura installer and install it on the SSD.
  * But first, before any of that, just make sure that you really cannot install Monterey/Ventura from a non-OEM drive. Attempt to download the installer on a USB or blank SSD first.
* [Cannot install older versions of macOS on Monterey](https://osxdaily.com/2022/03/21/how-to-downgrade-macos-monterey-to-macos-big-sur/)
* [Apple silicon and Intel-based internet recovery](https://support.apple.com/en-us/HT201255)
* How to format drives for Monterey, such as the required [file system](https://support.apple.com/guide/disk-utility/file-system-formats-dsku19ed921c/mac) and [partition scheme](https://support.apple.com/guide/disk-utility/partition-schemes-dsku1c614201/mac) (and other versions of macOS)
* **To check the amount of data on a drive before cloning**
* [How to disassemble a Mac mini Late 2014](https://www.ifixit.com/Guide/Mac+mini+Late+2014+Hard+Drive+Replacement/32815)
* [Mac mini Logic Board Removal Tool](https://www.ifixit.com/Store/Tools/Mac-mini-Logic-Board-Removal-Tool/IF145-159?o=3) required for disassembly
### What I could have done better:
* Did NOT check hard drive dimensions. Although not plausible to be anything but a 2.5" drive due to size of device, I still didn't check and could have obtained a new drive for nothing.