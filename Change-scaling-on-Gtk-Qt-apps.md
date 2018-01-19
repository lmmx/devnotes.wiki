In short, add to your dotfiles [exports](https://github.com/lmmx/dotfiles/blob/master/bashrc/bashrc_exports) file:

    # HiDPI for GTK+ apps
    export GDK_SCALE=2
    export GDK_DPI_SCALE=0.5
    # HiDPI for QT
    export QT_DEVICE_PIXEL_RATIO=2

- see [this SO Q&A](https://stackoverflow.com/questions/25048987/in-gtk-linux-whats-the-correct-way-to-get-the-dpi-scale-factor#30644837)
- GNOME blog: "[HiDPI Support in GNOME](https://blogs.gnome.org/alexl/2013/06/28/hidpi-support-in-gnome/)"
  - [associated docs](https://developer.gnome.org/gtk3/stable/gtk-x11.html)
- Wikipedia: [list of GTK+ applications](https://en.wikipedia.org/wiki/List_of_GTK%2B_applications)