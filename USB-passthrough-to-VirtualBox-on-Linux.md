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

## Further observations while debugging

[This Q&A](https://askubuntu.com/questions/510086/virtualbox-usb-device-error-ns-error-failure-0x80004005-on-ubuntu-14-04-x64-vi#792141)
suggests `virtualbox-dkms` as a solution,
but this would remove the `virtualbox-6.1` package which I put my
VMs on! So this isn't an acceptable solution.

The specific error is:

> Failed to attach the USB device [USB Device Name Goes Here] to the virtual machine

and this expands to:

> Failed to create a proxy device for the USB device
> (Error: `VERR_PDM_NO_USB_PORTS`
> Result code: `NS_ERROR_FAILURE (Ox80004005)`
> Component: ConsoleWrap
> Interface: IConsole ...
