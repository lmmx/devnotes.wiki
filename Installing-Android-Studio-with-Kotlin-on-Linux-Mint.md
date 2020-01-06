When trying to install Android Studio from the _Software Manager_ to begin Kotlin development on Linux Mint I received this error:

> "Error deploying: While trying to apply extra data: runtime/org.freedesktop.Platform/x86_64/19.08 not installed"

and followed the advice given [here](https://www.reddit.com/r/Ubuntu/comments/d95jh3/unable_to_update_gnome_application_platform/) to install the [`flatpak`](https://en.wikipedia.org/wiki/Flatpak) runtime required for Android Studio:

```sh
flatpak install flathub org.freedesktop.Platform/x86_64/19.08
```

which took a few minutes, followed by running `flatpak update`.