#### Problem
**Mac mini is slow.** Device took several minutes to boot and many more to respond after any user input. Basically unusable.
### My process
* Determine if the device had a spinning hard drive
  * In my experience, slow devices are frequently caused by failing HDDs. I laid my hand upon the top of the device and felt mechanical whirring, confirming my suspicions. I further confirmed this by viewing the device's specifications on [Everymac.com](https://everymac.com/systems/apple/mac_mini/specs/mac-mini-core-i5-2.6-late-2014-specs.html).
* I gathered some materials for the operation:
  * Samsung 870 EVO 500GB SATA 2.5" SSD
  * USB to SATA 2.5" Adapter
  * Multiple USB drives containing installers for macOS Catalina and High Sierra
> Because the Mac mini was too slow to use, I used a [MacBook Pro 13-inch M1 (2020)](https://everymac.com/systems/apple/macbook_pro/specs/macbook-pro-m1-8-core-13-2020-specs.html) for any preparatory work.
* Install macOS Monterey on the unused Samsung SSD
  * Booted into [macOS Recovery](https://support.apple.com/guide/mac-help/macos-recovery-a-mac-apple-silicon-mchl82829c17/12.0/mac/12.0#mchl5abfbb29) on the MacBook by shutting down the device then holding the power button until the “Loading startup options” appeared.
  * Formatted the SSD in Disk Utility by choosing the [APFS file system](https://support.apple.com/guide/disk-utility/file-system-formats-dsku19ed921c/mac) and the [GUID Partition Map](https://support.apple.com/guide/disk-utility/partition-schemes-dsku1c614201/mac).
  * This installed overnight, and in the morning, the MacBook showed its normal log-in screen. (Remember this fact.) 
  * Before going to the next step, I decided to boot to the SSD for good measure. The SSD appeared as a bootable startup disk but would not let me boot. Upon further inspection of the drive's root directory, I found that there was no data within the 'Users' folder. I then realized that after the macOS Monterey installation had finished, there had been no options for user creation and OS configuration; it just booted to the MacBook. This made me think that leaving the installation to complete overnight had been the cause, that the MacBook had gone to sleep and canceled the necessary OS-configuration screen. 
* I attempted many things to install macOS Monterey onto the SSD:
  * Tried to install macOS Monterey using Recovery a few more times, making sure to watch the ending stages of the install so I could attempt to catch the OS-configuration screen. I noticed that during the countdown, it would hang around "Less than a minute remaining" for much more than a minute. Then it would attempt to restart, fail, then reboot to the MacBook. 
  * I installed an available system update to the MacBook. I tried the Recovery installation once more which still didn't work. This made me realize that it was either the SSD, the Recovery installer, or the physical MacBook itself that was causing the issue.
  * I tried to install macOS Monterey on another external HDD which also did not work, telling me that the drive was not the issue. I now suspected issues with the drive-formatting or installing Monterey via Recovery.
  * Different formatting options for the SSD including file systems and partition maps. Later learned these were incompatible for Monterey (refer to the above links).
  * Downloaded the macOS Monterey installer on the MacBook to do a manual OS install, which failed.
  * Tried to download older versions of macOS installers along with using the aforementioned macOS USB installers, which also all failed. Later learned that I cannot install macOS operating systems on a computer or even an external drive that are **older than the operating system that came with the source computer.** So this means I couldn't install any operating system earlier than Monterey on the MacBook or any other drive. Also specifically with Monterey, you cannot install older operating systems.
  * But then why did the Monterey installations fail on the MacBook? If you can't install earlier operating systems, you should still be able to install the native OS, right? Apparently not. On M1 Apple Silicon Macs, you cannot install operating systems onto non-OEM Apple drives and because the SSD was a Samsung drive, it couldn't install. The MacBook was causing the problem. 
  * Now I needed an Intel-based Apple device and the only other device that was available to me was the slow Mac mini. This means I had to install Monterey onto the SSD via the Mac mini instead of the MacBook because **Monterey was not older than the OS that came installed on the Mac mini (it's from 2014).** Also, because the Mac mini was Intel-based instead of Apple Silicon, I didn't have to worry about the SSD being non-Apple. 
  * I plugged the SSD into the Mac mini with the USB to SATA adapter, booted into macOS Recovery using Option+Shift+R (cite) due to it being Intel-based, and successfully installed it on the drive.
* I began Migration Assistant while booted to the SSD and chose to move the Mac mini's data to the SSD. 
  * However I failed to acknowledge how much data was on the Mac mini's HDD before choosing a 500GB SSD for the clone. Unfortunately it turned out to be over 500GB of data.
  * We ordered a Samsung 870 EVO 1TB SATA 2.5" SSD and then restarted the Migration Assistant transfer which was successful.
* Disassembled the Mac mini to replace the HDD with the SSD only to be stopped due to missing a required piece of hardware for disassembly. We ordered the part and successfully replaced the drive.
* Attached the HDD to the Mac mini via the USB to SATA adapter and migrated its data to the main drive, which is now the SSD. The performance is notably better and the response-time is much faster, booting up in roughly ten seconds.
### Things I learned
* Apple silicon internet recovery
* m1 cannot install on non-oem drives
* monterey cannot downgrade naturally without wiping and starting over
* Mac mini tool required for disassembly
### What I could have done better:
* Did NOT check hard drive dimensions. Although not plausible to be anything but a 2.5" drive due to size of device, I still didn't check and could have obtained a new drive for nothing.