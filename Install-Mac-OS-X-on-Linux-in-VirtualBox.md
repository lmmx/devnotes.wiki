Grab the DMG from [here](https://support.apple.com/en-us/HT211683)
and create a new Mac OS X VM in VirtualBox (available on the Linux
Software Manager or [from the VB website](https://www.virtualbox.org/wiki/Linux_Downloads)
if you have a poor internet connection

- Opt for VDI storage
- When prompted for a DMG/ISO image select the downloaded official image

I got an error about the CPU ID, and a second error about hardware acceleration
both of which are apparently to do with my BIOS settings

I opened the BIOS settings (for me, by selecting the "UEFI" option at the grub menu)
and the closest sounding option was to enable "Intel VMX Virtualization Technology"
(whereas VirtualBox suggested "VT-x" instead).

After changing this, the VirtualBox dialogue under `Machine > Settings` no longer
showed an "invalid settings configuration" message at the bottom, and now 
allowed me to make changes to the settings.

Upon starting the VM, I got a console:

```
UEFI Interactive SHell v2.2
EDK II
UEFI v2.70 (EDK II, 0x00010000)
Mapping table
	BLK0 Alias(s):
		PciRoot(0x0)/Pci (0x1F,0x2)/Sata (0x0,0xFFFF,0x0)
	BLK1 Alias(s):
		PciRoot(0x0)/Pci (0x1F,0x2)/Sata (0x0,0xFFFF,0x0)
Press ESC in 1 seconds to skip startup.nsh or any other key to continue.
Shell>
```
