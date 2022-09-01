### Problem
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
  * This installed overnight and in the morning, the MacBook showed its normal log-in screen.
### Things I learned
* Apple silicon internet recovery
* m1 cannot install on non-oem drives
* m1 cannot install any OSs older than the native OS
### What I could have done better:
* Did NOT check hard drive dimensions. Although not plausible to be anything but a 2.5" drive due to size of device, I still didn't check and could have obtained a new drive for nothing.