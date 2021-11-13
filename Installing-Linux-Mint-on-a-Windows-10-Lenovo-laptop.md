Before entering the live USB you need to ensure the fast startup power setting is disabled, so that the machine fully powers off. To my understanding, you do so as otherwise when you exit the live USB via 'shut down' it won't actually shut down and you'll have to hard power off the machine (no bueno).

- Go to 'Power Options' > 'System Settings' ("change what the power buttons do")
- "Change settings that are currently unavailable" to allow you to uncheck "turn on fast startup (recommended)"
- Picture guide here: https://winaero.com/how-to-disable-or-enable-fast-startup-in-windows-8-1/

After burning a live USB onto a flash drive, I booted and found the keyboard wasn’t working. I used the on-screen virtual keyboard (under Accessibility in the settings) to type into the Terminal ([via](https://askubuntu.com/questions/774949/how-to-disable-and-enable-keyboard-on-lenovo-yoga))

```sh
xinput list
```

This lists the input devices, and in my case the keyboard (“AT Translated Set 2 keyboard”) was id number 12, meaning I could enable it with:

```sh
xinput --set-prop 12 "Device Enabled" 1
```

---

## What to do if the keyboard isn't in the `xinput list`

After exiting and re-entering the live USB, I found the keyboard was no longer in the input list.

As [mentioned in this question](https://askubuntu.com/q/1352604/266014) it takes 10 minutes or so (in which time I tried pressing buttons like Alt + Tab, Enter, etc.) before the keyboard shows in the list. This indeed showed up in the `dmesg` output.

In fact, the keyboard was enabled at this point, and I didn't need to use the `xinput --set-prop` command!

Various approaches put forward [here](https://askubuntu.com/questions/916465/ubuntu-17-04-keyboard-not-responding-after-suspend)
and [here](https://askubuntu.com/questions/1352604/ubuntu-20-04-keyboard-not-working-on-lenovo-yoga-slim-7i-pro) include:

```sh
GRUB_CMDLINE_LINUX_DEFAULT="i8042.direct i8042.dumbkbd"
```

[One answer](https://askubuntu.com/a/1002321/266014) says that LED functionality can be preserved by:

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i8042.reset"
```

[Elsewhere](https://askubuntu.com/a/940323/266014) it's proposed to check compatibility with `dmesg | grep i8042`, which gives me a few lines including one saying

```
PS/2 appears to have AUX port disabled, if this is incorrect please boot with i8042.nopnp
```

---

The keyboard worked but the trackpad ("Glass sense touchpad") did not, only the touch screen. [This](https://forums.linuxmint.com/viewtopic.php?t=287641) suggested editing the grub file (`sudo xed /etc/default/grub`)

```sh
GRUB_CMDLINE_LINUX_DEFAULT="psmouse.synaptics_intertouch=0 quiet splash"
```