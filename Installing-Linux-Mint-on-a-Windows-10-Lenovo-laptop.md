After burning a live USB onto a flash drive, I booted and found the keyboard wasn’t working. I used the on-screen virtual keyboard (under Accessibility in the settings) to type into the Terminal ([via](https://askubuntu.com/questions/774949/how-to-disable-and-enable-keyboard-on-lenovo-yoga))

```sh
xinput list
xinput --set-prop 12 "Device Enabled" 1
```

where 12 was the id given for the keyboard (“AT Translated Set 2 keyboard”)

The keyboard worked but the trackpad ("Glass sense touchpad") did not, only the touch screen. [This](https://forums.linuxmint.com/viewtopic.php?t=287641) suggested editing the grub file

- That required `sudo xed /etc/default/grub`

```sh
GRUB_CMDLINE_LINUX_DEFAULT="psmouse.synaptics_intertouch=0 quiet splash"
```

but I don't have a grub file while only in the live USB, so I decided to install first, fix hardware later.