> Via [[Notes on resizing partitions to install Linux Mint 20.1]]

After installing Mint, if you have an unsupported graphics card (e.g. NVIDIA) you will see a “Check your video drivers” popup in the corner of the screen (clicking which will run [`com.linuxmint.mintdrivers`](https://github.com/linuxmint/mintdrivers))

> Your system is currently running without video hardware acceleration.
>
> You may experience poor performance and high CPU usage

If you want to exit, you can access it again from the menu by searching “driver manager”

There are two options:

- [ ] `nvidia-driver-460` (recommended)
- [ ] `xserver-xorg-video-nouveau` (open-source)

The latter will be selected but you should select the first (“Nvidia driver metapackage”)