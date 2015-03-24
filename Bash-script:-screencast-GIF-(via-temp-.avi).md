Using [`ffcast`](https://github.com/lolilolicon/FFcast) with [`xrectsel`](https://github.com/lolilolicon/xrectsel)

```bash
mkdir /home/louis/opt/FFcast
chmod 777 /home/louis/opt/FFcast
cd FFcast && ./bootstrap && ./configure --enable-xrectsel --prefix /usr --libexecdir /usr/lib --sysconfdir /etc && make && make DESTDIR="/home/louis/opt/FFcast" install
chmod 755 /home/louis/opt/FFcast
```

If `unable to located package autoreconf` install `dh-autoreconf`

```bash
sudo apt-get install dh-autoreconf
```

[via](http://askubuntu.com/questions/265471/autoreconf-not-found-error-during-making-qemu-1-4-0)