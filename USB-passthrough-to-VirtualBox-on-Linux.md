After installing the VirtualBox extension pack and guest additions I still couldn't
get a USB to pass into the VM.

The extension pack is available on the Downloads page of the VirtualBox website.

The guest additions file was an ISO which now ships with VirtualBox, and you can find it
on your machine with

```sh
find / -iname "VBoxGuestAdditions.iso" 2> /dev/null
```

in my case it was at `/usr/share/virtualbox/VBoxGuestAdditions.iso`.

- To run it click Devices on the VM's toolbar then "Insert Guest Additions CD Image"
  and select this file.

All that I achieved was to move from USB 1.1 (OHCI) to USB 2.0 (OHCI + EHCI) controller,
but this remained greyed out and unchangeable. With the VM powered off these
became modifiable, and once changed to USB 3.0 it worked as expected.

---

When the USB controller was at USB 1.1 or 2.0 rather than 3.0, the error shown
in the VM was:

> Failed to attach the USB device [USB Device Name Goes Here] to the virtual machine

and this expands to:

> Failed to create a proxy device for the USB device
> (Error: `VERR_PDM_NO_USB_PORTS`
> Result code: `NS_ERROR_FAILURE (Ox80004005)`
> Component: ConsoleWrap
> Interface: IConsole ...

I successfully plugged in an iPad USB to an Ubuntu VM, and a plain old
storage USB to both Ubuntu VM and macOS VM.

However when plugging an iPad into the macOS VM I received a popup in the host
(Linux) OS, announcing that

> Could not display "afc://00008103-..."
> Error: No such interface "org.gtk.vfs.Mount" on object at path /org/gtk/vfs/mount/1
> Please select another viewer and try again.

If this is done by selecting the device, it shows up once. If a filter is created
to target the iPad, it loops into trying to connect and then dropping it back to the host
repeatedly, with the result that many popups are created.

Another popup also appears:

> The folder contents could not be displayed.
> No such interface "org.gtk.vfs.Mount" on object at path /org/gtk/vfs/mount/1

This sounds similar to the reported behaviour on a QEMU/KVM alternative to VirtualBox,
[on StackOverflow
here](https://stackoverflow.com/questions/52617634/how-do-i-get-qemu-usb-passthrough-to-work-for-ipad-iphone)

- The question mentions two commands: `lsusb` on the Linux host and `ioreg -p IOUSB` on the
  macOS guest

I verified the same behaviour is seen for my setup, but rather than "a few seconds", I see the
device appear for less than 0.2 seconds, using the following command to log to the terminal
and then break the loop and review as soon as I see it change:

```sh
for i in {1..1000}; do clear; echo $i; lsusb; sleep 0.2; done
```

It only disappeared once, at the 24th time step (other names and all IDs are removed here):

```
23
Bus 002 Device 002: ID ... SD
Bus 002 Device 001: ID ... LF
Bus 001 Device 003: ID ... LU
Bus 001 Device 002: ID ... GL
Bus 001 Device 034: ID 05ac:12ab Apple, Inc. iPad 4/Mini1
Bus 001 Device 004: ID ... AC
Bus 001 Device 001: ID ... LF2
24
Bus 002 Device 002: ID ... SD
Bus 002 Device 001: ID ... LF
Bus 001 Device 003: ID ... LU
Bus 001 Device 002: ID ... GL
Bus 001 Device 004: ID ... AC
Bus 001 Device 001: ID ... LF2
25
Bus 002 Device 002: ID ... SD
Bus 002 Device 001: ID ... LF
Bus 001 Device 003: ID ... LU
Bus 001 Device 002: ID ... GL
Bus 001 Device 035: ID 05ac:12ab Apple, Inc. iPad 4/Mini1
Bus 001 Device 004: ID ... AC
Bus 001 Device 001: ID ... LF2
```

Note:

- the iPad's device number increments from 034 to 035
- the device ID remains "05ac:12ab"

While this took place, I left `dmesg -w` running [on the Linux host] and could see this
device number registered upon trying to attach the iPad to the VM:

```
[136350.933660] ipheth 1-4:4.2: Apple iPhone USB Ethernet now disconnected
[136351.165629] usb 1-4: reset high-speed USB device number 34 using xhci_hcd
[136351.345692] usb 1-4: USB disconnect, device number 34
[136351.785536] usb 1-4: new high-speed USB device number 35 using xhci_hcd
[136351.937974] usb 1-4: New USB device found, idVendor=05ac, idProduct=12ab, bcdDevice=13.04
[136351.937976] usb 1-4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[136351.937978] usb 1-4: Product: iPad
[136351.937979] usb 1-4: Manufacturer: Apple Inc.
[136351.937980] usb 1-4: SerialNumber: ...
[136351.965157] ipheth 1-4:4.2: Apple iPhone USB Ethernet device attached
[136351.967413] ipheth 1-4:4.2 ...: renamed from eth0
```

- again the serial number and an ID number are removed here
- xHCI is the controller for USB 3.0, "HCD" stands for host-controller driver

I came across [this blog post from
2018](https://www.linuxquestions.org/questions/blog/kingbeowulf-74138/qemu-usb-passthrough-with-specifics-for-iphone-37830/)
which indicates it has been done successfully.

I realised at this point that I hadn't been able to install the Guest Additions by clicking the
menu item under Devices on the VM toolbar, but there was a disk icon on the desktop which when
opened showed a `.pkg` file with what looked like an installer icon. This led to a wizard which
then failed, Apple showing a "System Extension Blocked" message.

After allowing this software in the macOS system settings a system restart was initiated,
which somehow reopened all the same windows... but this time the message remained
"the installation failed" with no further info.

A Q&A
[here](https://apple.stackexchange.com/questions/413247/virtualbox-cant-install-guest-additions-big-sur)
says that Big Sur in fact cannot install guest additions. This leaves the open question
of whether installing the guest additions to the VM before upgrading the VM would have allowed
both to coexist... Since in this case the VM was upgraded from Mojave

...upon retrying after installing the guest additions on a Mojave VM, before upgrading to Big Sur,
I found I still could not get it to register the iPad on a macOS guest without dropping it back to the host.

I also tried to find and kill `gphoto2` processes because of the line in the `dmesg -w` output
about gphoto2 and the interface 0 being claimed, but this didn't work

```
pgrep -fla gphoto2
112162 /usr/libexec/gvfs-gphoto2-volume-monitor
112170 /usr/libexec/gvfsd-gphoto2 --spawner :1.6 /org/gtk/gvfs/exec_spaw/81
```

Followed by `pkill -f gphoto2`. The processes just get recreated (because there's an
underlying service no doubt).

To stop the service you'd use:

```sh
systemctl --user stop gvfs-afc-volume-monitor.service gvfs-gphoto2-volume-monitor.service gvfs-mtp-volume-monitor.service
```

After running this, plugging in the iPad no longer brings up the automatic opening of the device as
a device containing pictures, and it no longer shows up in the Linux host as a storage drive. The
`dmesg -w` output shows there was a successful registration of the device however.

Now, adding a filter to the VM and adding the device will put it back into the loop of
connecting and disconnecting (as shown in `dmesg -w` output) but there are no longer the Nemo
file explorer windows opened each time it does so

- Trying to remove the device will not work as it is in the middle of reconnecting each time,
  so instead you should remove the filter to disconnect it from the VM and break out of this loop.

(Side note)

The following would disable them at boot, but I wouldn't recommend changing this:

```sh
systemctl --user disable gvfs-afc-volume-monitor.service gvfs-gphoto2-volume-monitor.service gvfs-mtp-volume-monitor.service
```

- [via](https://github.com/eRadical/ansible-my-fedora-workstation/issues/11), "YMMV"

One further suggestion [I didn't expect to work] was to `chown` the file (user/group).
I read elsewhere you should use udev rules not ownership, but since the files themselves were
temporary I thought it couldn't hurt.

```sh
sudo chown louis:louis /dev/bus/usb/001/093
```

changed the ownership of the device ID of the iPad, but the same result (looping in and out,
incrementing the device ID each time) was still seen.

udev rules are used to set persistent device permissions (as in, persisting for the same device
even though its device number is changing each time).

- See [archlinux wiki](https://wiki.archlinux.org/title/Udev)
- See [this concise guide](http://reactivated.net/writing_udev_rules.html)

There's another suggestion [in this
thread](https://www.reddit.com/r/linuxquestions/comments/gfi31i/can_gvfs_be_disabled_and_removed/) to

```sh
systemctl --user stop gvfs* 
```

...but the list of commands there seems a bit chaotic/over the top 
