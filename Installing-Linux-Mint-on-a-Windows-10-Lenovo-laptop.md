Before entering the live USB you need to ensure the fast startup power setting is disabled, so that the machine fully powers off. To my understanding, you do so as otherwise when you exit the live USB via 'shut down' it won't actually shut down and you'll have to hard power off the machine (no bueno).

- Go to 'Power Options' > 'System Settings' ("change what the power buttons do")
- "Change settings that are currently unavailable" to allow you to uncheck "turn on fast startup (recommended)"
- Picture guide here: https://winaero.com/how-to-disable-or-enable-fast-startup-in-windows-8-1/

After burning a live USB onto a flash drive, I booted and found the keyboard wasn’t working. I used the on-screen virtual keyboard (under Accessibility in the settings) to type into the Terminal ([via](https://askubuntu.com/questions/774949/how-to-disable-and-enable-keyboard-on-lenovo-yoga))

```sh
xinput list
xinput --set-prop 12 "Device Enabled" 1
```

where 12 was the id given for the keyboard (“AT Translated Set 2 keyboard”)

The keyboard worked but the trackpad ("Glass sense touchpad") did not, only the touch screen. [This](https://forums.linuxmint.com/viewtopic.php?t=287641) suggested editing the grub file (`sudo xed /etc/default/grub`)

```sh
GRUB_CMDLINE_LINUX_DEFAULT="psmouse.synaptics_intertouch=0 quiet splash"
```