* Med-Tech Gases Job
    * Problem: Customer reports that their laptop cannot connect to the wired network via Ethernet and thus cannot print
    * There was a daisy-chain of Ethernet wires that eventually connected to the wall:
        * From computer port to phone port
        * From phone port to injector (with another Ethernet wire providing power to the phone itself via the injector)
        * From injector to wall
        *
![PoE Injector](https://remake.fs.com/images/community/upload/kindEditor/202106/28/poe-injector-wokring-principle-1624853740-8asXkja5t6.jpg)
    * Used a Fluke to test each wire with the Cable Mapping setting, all signed OK
    * Plugged one end of the Fluke to the Ethernet wire connecting to the laptop and waved the other end near the patch panel, no signal
    * Plugged the first end into the wire most near the wall and then found a signal near the patch panel, meaning that one of the wires or devices between the cable nearest the wall and the computer was faulty
    * Suspected that the injector was causing the loss of signal because all the wires had signaled OK
    * Re-tested the wire connected directly to the laptop on the Cable Mapping setting, which signaled a single error beep and then repeatedly signaled OK
    * Replaced the wire in question, providing the customer with a connection
    * The laptop could not print PDFs to the local printer via Adobe Acrobat, only when opened through a browser or other medium

* Windows Version Naming Schemes
    * Ex: Windows 10 1809 (Released September 2018, 09/18).
    * Ex: Windows 10 21H1 (Released in the first half (H1) of 2021).

* A PoE injector is a small device that plugs into an outlet and in turn adds power to an Ethernet cable.

* If fans are running very fast and heating up, check CPU clock speeds and compare it to the base speed. A customer complained of this and had Intel TurboBoost enabled.