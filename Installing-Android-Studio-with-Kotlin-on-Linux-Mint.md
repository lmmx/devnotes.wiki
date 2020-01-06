When trying to install Android Studio from the _Software Manager_ to begin Kotlin development on Linux Mint I received this error:

> "Error deploying: While trying to apply extra data: runtime/org.freedesktop.Platform/x86_64/19.08 not installed"

and followed the advice given [here](https://www.reddit.com/r/Ubuntu/comments/d95jh3/unable_to_update_gnome_application_platform/) to install the [`flatpak`](https://en.wikipedia.org/wiki/Flatpak) runtime required for Android Studio:

```sh
flatpak install flathub org.freedesktop.Platform/x86_64/19.08
```

which took ~5 minutes, then failed with the error message:

> Warning: Failed to install org.freedesktop.Platform.openh264/x86_64/19.08: runtime/org.freedesktop.Platform.openh264/x86_64/19.08 needs a later flatpak version (1.4.2;1.2.5;1.0.9;)

so I updated `flatpak` by running `sudo apt-get install --only-upgrade flatpak` which took it to v 1.0.9, followed by running `flatpak update` which told me it then needed:

> Required runtime for org.gtk.Gtk3theme.Mint-Y/x86_64/3.22 (runtime/org.freedesktop.Platform/x86_64/18.08) found in remote flathub

So I waited for it to do that (thinking I would still need to install `x86_64/19.08`) but upon running

```sh
flatpak install flathub org.freedesktop.Platform/x86_64/19.08
```

it was already installed. Software Manager had not become aware of these changes, so I restarted it, after which only one file now needed to be installed (a 'locale' library), and the installation of Android Studio proceeded without a problem.

## KVM installation

Following [these instructions](https://developer.android.com/studio/run/emulator-acceleration#vm-linux):

```sh
sudo apt-get install cpu-checker
egrep -c '(vmx|svm)' /proc/cpuinfo
kvm-ok
```

and then if it says KVM can be used:

```sh
sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils ia32-libs-multiarch
```