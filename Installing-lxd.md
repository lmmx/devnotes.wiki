(Previously: [[installing lxc]])

- Don't want to install? [Try `lxd` online here](https://linuxcontainers.org/lxd/try-it/)!

---

LXD 4.0 can be installed via Snap (not via apt, debian packages are only available up to LXD 3.0)

Snap can be installed on Linux Mint [as detailed here](https://snapcraft.io/docs/installing-snap-on-linux-mint)

> To install snap from the Software Manager application, search for snapd and click Install.
>
> Alternatively, snapd can be installed from the command line:
>
> ```sh
> sudo apt install snapd
> ```

Then

```sh
snap install lxd
```

- Note that it appears to freeze at the moment it says `Set up snap "snapd" security profiles` but then it will continue,
  this message does not mean you have to do anything
- It tells you to restart (so that `/snap/bin` will be in your PATH) but if you want to do this later, run

  ```sh
  export PATH="$PATH:/snap/bin"
  ```

Running `lxc` now gives its help page:

```sh
Description:
  Command line client for LXD

  All of LXD's features can be driven through the various commands below.
  For help with any of those, simply call them with --help.

Usage:
  lxc [command]

Available Commands:
  alias       Manage command aliases
  cluster     Manage cluster members
  config      Manage instance and server configuration options
  console     Attach to instance consoles
  copy        Copy instances within or in between LXD servers
  delete      Delete instances and snapshots
  exec        Execute commands in instances
  export      Export instance backups
  file        Manage files in instances
  help        Help about any command
  image       Manage images
  import      Import instance backups
  info        Show instance or server information
  launch      Create and start instances from images
  list        List instances
  move        Move instances within or in between LXD servers
  network     Manage and attach instances to networks
  operation   List, show and delete background operations
  profile     Manage profiles
  project     Manage projects
  publish     Publish instances as images
  remote      Manage the list of remote servers
  rename      Rename instances and snapshots
  restart     Restart instances
  restore     Restore instances from snapshots
  snapshot    Create instance snapshots
  start       Start instances
  stop        Stop instances
  storage     Manage storage pools and volumes
  version     Show local and remote versions

Flags:
      --all              Show less common commands
      --debug            Show all debug messages
      --force-local      Force using the local unix socket
  -h, --help             Print help
      --project string   Override the source project
  -q, --quiet            Don't show progress information
  -v, --verbose          Show all information messages
      --version          Print version number

Use "lxc [command] --help" for more information about a command.
```

(Note that you really should restart though!)

Upon first running, you are advised to run `lxd init`, which will set up a config
(options [explained here](https://linuxcontainers.org/lxd/getting-started-cli/#initial-configuration)):

- clustering
  - sounds cool but maybe not for a first attempt
- MAAS
- network bridge
  - "provides network access for the instances", LXD will create it by default
- storage pools
- network access
- automatic image update
- "YAML lxd init preseed"
  - "Will display a summary of your chosen configuration options in the terminal"

If you try running `lxd init` without `sudo` you will get [an error](https://github.com/lxc/lxd/issues/275)

> error: Get http://unix.socket/1.0: dial unix /var/lib/lxd/unix.socket: connection refused

To create and put yourself in the `lxd` group so you'll have permission, you have 2 options

- `newgrp lxd` logs into a new group session (all files/folders will be in the `lxd` group)
- `sudo gpasswd -a $USER lxd` (this didn't work for me but I'll list it anyway)

For now I'm either going with `sudo -i` then `lxc list` without `sudo` or running `newgrp lxd`,
using this bashrc function

```sh
function enter_lxd_grp() { newgrp lxd; }
```

I'm not sure if this can be worked
around as unfortunately

> On package installation, all members of the admin and sudoers group are automatically added to the
> lxd group. However groups are only effective after a new session is open.

In other words after `newgrp lxd` is run, logging in as a different group.

> So you can either close your user session and open a new one or run "newgrp lxd" in your shell prior
> to running any lxc command.

It's not great but it's better than `sudo -i` I guess? and I don't think creating files and folders
with group permissions set to `lxd` is going to be a problem? But we will see I guess...

---

OK so now that's set up, `lxc` commands will work

```sh
lxc image list
```
⇣
```STDOUT
+-------+-------------+--------+-------------+--------------+------+------+-------------+
| ALIAS | FINGERPRINT | PUBLIC | DESCRIPTION | ARCHITECTURE | TYPE | SIZE | UPLOAD DATE |
+-------+-------------+--------+-------------+--------------+------+------+-------------+
```

As can be seen, I don't have any images, which can be solved by retrieving a remote image list.

But first, I'll do the `lxd init`, and here is the print out

```yaml
Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: 
Name of the new storage pool [default=default]: 
Name of the storage backend to use (lvm, ceph, btrfs, dir) [default=btrfs]: dir
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: 
What should the new bridge be called? [default=lxdbr0]: 
What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
Would you like LXD to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] 
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: yes
config: {}
networks:
- config:
    ipv4.address: auto
    ipv6.address: auto
  description: ""
  name: lxdbr0
  type: ""
storage_pools:
- config: {}
  description: ""
  name: default
  driver: dir
profiles:
- config: {}
  description: ""
  devices:
    eth0:
      name: eth0
      network: lxdbr0
      type: nic
    root:
      path: /
      pool: default
      type: disk
  name: default
cluster: null
```

I chose "dir" as the storage method, which was "bad" in the sense that it doesn't use
optimised image storage/container creation/snapshot creation/transfer etc. etc.
This is the fallback storage method used when nothing else is configured, and will be much slower
than others

To remove the default storage pool and try again I run

```sh
lxc storage delete default
```

But this isn't possible as it's in use in the default profile, so first you have to
blank out the default profile

```sh
printf 'config: {}\ndevices: {}' | lxc profile edit default
```

then, now the default storage pool isn't used in any profile, delete that with the line above,
and re-run the `lxd init`: I found that the default storage changed from `btrfs` to `zfs`.
It should default to `btrfs` on a BTRFS-based file system, as it did at first (weird bug).
After doing some reading I opted to stay with the default suggestion of ZFS. Fedora is an
example of an OS which is on BTRFS, and I read Ubuntu 18.04 "ships" with ZFS.

- **Update** later I got an error which suggested I should in fact have chosen ZFS, see below

- See [these docs](https://linuxcontainers.org/lxd/docs/master/storage.html#where-to-store-lxd-data) for storage comparison
  - ZFS is better if quotas are desired, BTRFS can have trouble enforcing quotas
  - it's also recommended to dedicate a partition to the storage pool but not straight away I don't
    think...

> ZFS
>
> - LXD can use any zpool or part of a zpool. `storage.zfs_pool_name` must be set to the path to be used.
> - ZFS doesn't have to (and shouldn't be) mounted on `/var/lib/lxd`
> - Uses ZFS filesystems for images, then snapshots and clones to create containers and snapshots.
> - Due to the way copy-on-write works in ZFS, parent filesystems can't be removed until all
>   children are gone. As a result, LXD will automatically rename any removed but still referenced
>   object to a random deleted/ path and keep it until such time the references are gone and it can
>   safely be removed.
> - ZFS as it is today doesn't support delegating part of a pool to a container user. Upstream is
>   actively working on this.
> - ZFS doesn't support restoring from snapshots other than the latest one. You can however create
>   new containers from older snapshots which makes it possible to confirm the snapshots is indeed what
>   you want to restore before you remove the newer snapshots.
>
> Also note that container copies use ZFS snapshots, so you also cannot restore a container to a
> snapshot taken before the last copy without having to also delete container copies.

Trying to set the network bridge raises another error, again as it already exists

> The requested network bridge "lxdbr0" already exists. Please choose another name.

To show it, run `lxc network list` then `lxc network delete lxdbr0` removes it, allowing
the name to be reassigned. (After thinking about it, I could probably have just skipped
recreating it but at least I learnt how this all works...)

```yaml
Would you like to use LXD clustering? (yes/no) [default=no]:
Do you want to configure a new storage pool? (yes/no) [default=yes]:
Name of the new storage pool [default=default]:
Name of the storage backend to use (lvm, zfs, ceph, btrfs, dir) [default=zfs]:
Create a new ZFS pool? (yes/no) [default=yes]:
Would you like to use an existing empty disk or partition? (yes/no) [default=no]:
Size in GB of the new loop device (1GB minimum) [default=30GB]:
Would you like to connect to a MAAS server? (yes/no) [default=no]:
Would you like to create a new local network bridge? (yes/no) [default=yes]:
What should the new bridge be called? [default=lxdbr0]:
The requested network bridge "lxdbr0" already exists. Please choose another name.
What should the new bridge be called? [default=lxdbr0]:
What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
Would you like LXD to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] 
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: yes
config: {}
networks:
- config:
    ipv4.address: auto
    ipv6.address: auto
  description: ""
  name: lxdbr0
  type: ""
storage_pools:
- config:
    size: 30GB
  description: ""
  name: default
  driver: zfs
profiles:
- config: {}
  description: ""
  devices:
    eth0:
      name: eth0
      network: lxdbr0
      type: nic
    root:
      path: /
      pool: default
      type: disk
  name: default
cluster: null
```

and we're done.

So back to the images: by running `lxc remote list` you can see the pre-installed remotes:

```STDOUT
+-----------------+------------------------------------------+---------------+-------------+--------+--------+
|      NAME       |                   URL                    |   PROTOCOL    |  AUTH TYPE  | PUBLIC | STATIC |
+-----------------+------------------------------------------+---------------+-------------+--------+--------+
| images          | https://images.linuxcontainers.org       | simplestreams | none        | YES    | NO     |
+-----------------+------------------------------------------+---------------+-------------+--------+--------+
| local (default) | unix://                                  | lxd           | file access | NO     | YES    |
+-----------------+------------------------------------------+---------------+-------------+--------+--------+
| ubuntu          | https://cloud-images.ubuntu.com/releases | simplestreams | none        | YES    | YES    |
+-----------------+------------------------------------------+---------------+-------------+--------+--------+
| ubuntu-daily    | https://cloud-images.ubuntu.com/daily    | simplestreams | none        | YES    | YES    |
+-----------------+------------------------------------------+---------------+-------------+--------+--------+
```

which shows that there's a remote called `images` which we can pull a remote image from: so we list
them with `lxc image list images: | less`

```STDOUT
+--------------------------------------+--------------+--------+----------------------------------------------+--------------+-----------------+-----------+-------------------------------+
|                ALIAS                 | FINGERPRINT  | PUBLIC |                 DESCRIPTION | ARCHITECTURE |      TYPE       |   SIZE    |          UPLOAD DATE          |
+--------------------------------------+--------------+--------+----------------------------------------------+--------------+-----------------+-----------+-------------------------------+
| alpine/3.9 (3 more)                  | 010267d95c38 | yes    | Alpine 3.9 amd64 (20200919_13:00) | x86_64       | VIRTUAL-MACHINE | 77.06MB   | Sep 19, 2020 at 12:00am (UTC) |
+--------------------------------------+--------------+--------+----------------------------------------------+--------------+-----------------+-----------+-------------------------------+
| alpine/3.9 (3 more)                  | e711488fafd0 | yes    | Alpine 3.9 amd64 (20200919_13:00) | x86_64       | CONTAINER       | 2.38MB    | Sep 19, 2020 at 12:00am (UTC) |
+--------------------------------------+--------------+--------+----------------------------------------------+--------------+-----------------+-----------+-------------------------------+
...
```

from the file sizes of these first 2 it looks like some are "inflated" and some are "inflatable"
(VMs are much larger as I presume they are stored with all state, and containers will download
executables etc. and build themselves, but I'm not sure yet)

VMs are [a new feature](https://discuss.linuxcontainers.org/t/running-virtual-machines-with-lxd-4-0/7519)
in version 4.0 ([announced in
April](https://ubuntu.com/blog/lxd-4-0-lts-stable-release-is-now-available))

> LXD 4.0 natively supports virtual machines and thanks to a built-in agent, can have them behave
> almost like containers.

As explained [here](https://discuss.linuxcontainers.org/t/trying-lxd-virtual-machines/6182),

> This effectively lets you mix and match containers and virtual machines on the same system based
> on the workloads you want to run. Those virtual machines use the same profiles, networks and
> storage pools as the containers.
> 
> The VMs are run through qemu using separate VM images. To attempt to get feature parity with LXD
> containers, an agent is available which when run in the VM makes it possible to use lxc exec, lxc
> file, … the same way you would with a container.

Some features that VMs are incompatible with include GPU passthrough from the host.

Now that we've seen the image list, we can launch one from the remote.

Some other examples in the table from `lxc image list` were:

- `ubuntu/18.04` (AKA Ubuntu 18.04 Bionic Beaver)
  - container: 95MB
  - VM: 221MB
- `ubuntu/focal` (AKA Ubuntu 20.04 Focal Fossa)
  - container: 98MB
  - VM: 232 MB

These are both `x86_64` and there're one each of container/VM. 

- Note that the Alpine Linux distribution is 2MB/95MB for container/VM respectively,
  i.e. its VM is the same size as the container for Ubuntu! This is why it's considered
  a "lightweight" distro (but others still complain about its size and in Docker land
  they prefer a "slim" Python distro).

So let's launch one of these: the Ubuntu 18.04 one, and let's call it `first` since it's
the first container I've made in `lxc`

```sh
lxc launch images:ubuntu/18.04 first
```
⇣
```STDOUT
Creating first
Starting first
```

Notice that there was no mention of VMs so this will be launching a container.
To run a virtual machine you need to pass `--vm` (but there are extra steps for
official Ubuntu images, outlined
[here](https://discuss.linuxcontainers.org/t/running-virtual-machines-with-lxd-4-0/7519))

`lxc list` now shows that the container `first` is `RUNNING`

```STDOUT
+-------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| NAME  |  STATE  |         IPV4          |                     IPV6                      |   TYPE    | SNAPSHOTS |
+-------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| first | RUNNING | 10.208.246.224 (eth0) | fd42:9c64:8636:9b1f:216:3eff:fea3:821f (eth0) | CONTAINER | 0         |
+-------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
```

Note that IPv4 addresses beginning `10.` and IPv6 addresses beginning `fd:` are private addresses,
meaning they're like `127.` or `localhost` addresses (are not shared outside your network), so
if you show someone this they can't use it to access your network over the internet.

- See Wikipedia: [Private network](https://en.wikipedia.org/wiki/Private_network)

  >  IP packets originating from or addressed to a private IP address cannot be routed through the
  >  public Internet. 

The command to launch bash is a bit awkward and is conveniently aliased as `lxc shell`. This is not
listed when you run `lxc alias list` because it's part of the client.

`lxc shell mycontainer` will give `lxc exec mycontainer -- su -l` and give a login shell (as root)
by running `su -l` inside the container.

[This blog](https://blog.simos.info/using-command-aliases-in-lxd-to-exec-a-shell/) suggests
you replace this alias with a non-root login shell:

```sh
lxc alias add shell "exec @ARGS@ -- su -l ubuntu"
lxc shell mycontainer
```

Notice they've got a user called `ubuntu` and a container called `mycontainer` (I think).

To keep it more simple, I'm just going to launch `bash`, which is the more standard approach.

```sh
lxc exec first bash
```

This enters a root shell, at `/root/`

```sh
root@first:~# cat /etc/os-release
```
⇣
```STDOUT
NAME="Ubuntu"
VERSION="18.04.5 LTS (Bionic Beaver)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 18.04.5 LTS"
VERSION_ID="18.04"
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
VERSION_CODENAME=bionic
UBUNTU_CODENAME=bionic
```

So far so good, we can even access the internet

```sh
root@first:~# apt show firefox
```
⇣
```STDOUT
Package: firefox
Version: 80.0.1+build1-0ubuntu0.18.04.1
Priority: optional
Section: web
Origin: Ubuntu
Maintainer: Ubuntu Mozilla Team <ubuntu-mozillateam@lists.ubuntu.com>
Bugs: https://bugs.launchpad.net/ubuntu/+filebug
Installed-Size: 214 MB
Provides: gnome-www-browser, iceweasel, www-browser
Depends: lsb-release, libatk1.0-0 (>= 1.12.4), libc6 (>= 2.27), libcairo-gobject2 (>= 1.10.0),
libcairo2 (>= 1.10.0), libdbus-1-3 (>= 1.9.14), libdbus-glib-1-2 (>= 0.78), libfontconfig1 (>=
2.12), libfreetype6 (>= 2.3.5), libgcc1 (>= 1:3.3), libgdk-pixbuf2.0-0 (>= 2.22.0), libglib2.0-0 (>=
2.37.3), libgtk-3-0 (>= 3.4), libpango-1.0-0 (>= 1.22.0), libpangocairo-1.0-0 (>= 1.14.0),
libpangoft2-1.0-0 (>= 1.14.0), libstdc++6 (>= 6), libx11-6, libx11-xcb1, libxcb-shm0, libxcb1,
libxcomposite1 (>= 1:0.3-1), libxcursor1 (>> 1.1.2), libxdamage1 (>= 1:1.1), libxext6, libxfixes3,
libxi6, libxrender1, libxt6
Recommends: xul-ext-ubufox, libcanberra0, libdbusmenu-glib4, libdbusmenu-gtk3-4
Suggests: fonts-lyx
Replaces: kubuntu-firefox-installer
Task: ubuntu-desktop, kubuntu-desktop, kubuntu-full, xubuntu-desktop, lubuntu-gtk-desktop,
lubuntu-desktop, ubuntustudio-desktop, ubuntukylin-desktop, ubuntu-mate-core, ubuntu-mate-desktop
Xul-Appid: {ec8030f7-c20a-464f-9b0e-13a3a9e97384}
Supported: 5y
Download-Size: 55.4 MB
```

Let's go ahead and install firefox

```sh
apt install firefox
```

Note that you can also do this from the host by running

```sh
lxc exec first apt install firefox
```

- Try uninstalling firefox with `apt remove` then reinstall from the host to confirm this
- This command also works as `lxc exec first -- apt install firefox` but the `--` doesn't seem to be
  necessary.

```sh
lxc exec first which firefox
```
⇣
```STDOUT
/usr/bin/firefox
```

So now that we've updated the first container we can snapshot it to save this state,
as "ffirst" ("first" + "firefox")

```sh
lxc snapshot first ffirst
```

Now let's imagine something terrible happens and the container is damaged

```sh
lxc exec first -- rm -Rf /etc
```

Now the container won't run

```sh
lxc exec first bash
```
⇣
```STDOUT
I have no name!@first:~# 
```

Oops, oh well at least we can restore from our snapshot:

```sh
lxc restore first ffirst
lxc exec first bash
```
⇣
```STDOUT
root@first:~#
```

Say if I didn't want to go through the whole process of installing Firefox
on top of Ubuntu, I could save this hassle by publishing the `ffirst` snapshot
image for internal distribution with `lxc publish`

```sh
lxc publish first/ffirst --alias firefox-ubuntu
```
⇣
```STDOUT
Instance published with fingerprint: 5aeae506b8c73281748fa942fb8051e3c289ac675daa9b68149838cfe824aa34
```

Since I passed an alias name I get the much more readable name `firefox-ubuntu` which
I can use instead of the hash `5aeae506...`, which now shows in `lxc image list`

I'll now delete that `first` container as it's not useful to keep now I have the new image,

```sh
lxc stop first
lxc delete first
```

and now `lxc list` shows no running containers, and I can launch a new container using that new
image

```sh
lxc launch firefox-ubuntu second
```
⇣
```STDOUT
Creating second
Starting second                            
```

```sh
lxc list
```
⇣
```STDOUT
+--------+---------+----------------------+-----------------------------------------------+-----------+-----------+
|  NAME  |  STATE  |         IPV4         |                     IPV6                      |   TYPE    | SNAPSHOTS |
+--------+---------+----------------------+-----------------------------------------------+-----------+-----------+
| second | RUNNING | 10.208.246.38 (eth0) | fd42:9c64:8636:9b1f:216:3eff:fe6e:d734 (eth0) | CONTAINER | 0         |
+--------+---------+----------------------+-----------------------------------------------+-----------+-----------+
```

and this time we can see it comes with Firefox ready to go

```sh
lxc exec second which firefox
```
⇣
```STDOUT
/usr/bin/firefox
```

I can also easily pull any file from the container using `lxc file pull`

```sh
lxc file pull second/var/log/syslog .
```

which copies over the file `syslog` to the working directory on the host,

```sh
ls -l
```
⇣
```STDOUT
-rw-r----- 1 louis lxd   19912 Sep 20 12:58 syslog
```

Note that the group permission is lxd but the user permission is `louis` (me),
since I used `newgrp lxd` at the beginning. If I try to read this file from a
normal shell (user and group both `louis`) then it's not a problem.

Also note that the system logs go all the way back to the time I created the
`first` image, i.e. its history doesn't start at the time it was created
from the published image as `lxc launch firefox-ubuntu second` but from the
time it was created as `lxc launch images:ubuntu/18.04 first`.

Again we can delete that with

```sh
lxc stop second
lxc delete second
```

and lastly let's add a GUI viewing interface by putting `spicy`
in there too

```sh
lxc launch firefox-ubuntu third
lxc exec third apt install spice-client-gtk
lxc snapshot third spicythird
lxc publish third/spicythird --alias spicy-firefox-ubuntu
```

and now we have an image with both Firefox and `spicy`. SPICE is a protocol
for passing a GUI over the `VGA` virtual graphics port (as I understand it),

> You can now pass `--console=vga` to `lxc launch` or `lxc start` or `--type=vga` to `lxc console`. This
> relies on either `remote-viewer` or `spicy` being available on the client system. If neither are, the
> SPICE socket is mapped on the client and the path is provided.

i.e. we can see a visual GUI window in our host X server by stopping and then restarting
the container like so:

```sh
lxc launch spicy-firefox-ubuntu firstgui --console=vga
```

But nope: as we see, only a virtual machine can be made to run like this

```STDOUT
Creating firstgui
Starting firstgui                          
Error: VGA console is only supported by virtual machines
```

`lxc list` shows it was created however

```STDOUT
+----------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
|   NAME   |  STATE  |         IPV4          |                     IPV6                      |   TYPE    | SNAPSHOTS |
+----------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| firstgui | RUNNING | 10.208.246.254 (eth0) | fd42:9c64:8636:9b1f:216:3eff:fe43:2a98 (eth0) | CONTAINER | 0         |
+----------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| third    | STOPPED |                       |                                               | CONTAINER | 1         |
+----------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
```

No luck there, let's delete that last container.

```sh
lxc stop firstgui
lxc delete firstgui
```

Delete the one we snapshotted as `spicy-firefox-ubuntu` too

```sh
lxc delete third
```

---

Let's now retry getting a GUI as a VM this time. To do so we need to run a few extra steps as mentioned above,
and [described here](https://discuss.linuxcontainers.org/t/running-virtual-machines-with-lxd-4-0/7519)

> For official Ubuntu images, cloud-init must be used along with a config drive to seed a default
> user into the VM and allow console access.

Upon more careful inspection, and reading the full thread since April, there's no need to do this.
VM images are being built daily on the community `images:` remote, so that can be used. Apparently,
since the thread was made Ubuntu 20.04 is now being distributed from official Ubuntu remote with
`lxd-agent` installed so it no longer has trouble setting up its network config upon VM
initialisation.

However, I think it should be as simple as running with `--vm` after all.

---

So now we've prepared, we can try again

Recall that we tried to run this:

```sh
lxc launch spicy-firefox-ubuntu firstgui --console=vga
```

and now I'm going to again review the available images with

```sh
lxc image list images: | less
```

and select `ubuntu/18.04` to launch

- Note there's also a `ubuntu/18.04/cloud` one which might be plan B, and `ubuntu/focal` or
  `ubuntu/focal/cloud` as plans C and D!

```sh
lxc launch images:ubuntu/18.04 ub18vm --vm
```

This one's 200 MB so it takes a bit of downloading... (This is known as a 'cold start')

`lxc list` now shows it's active

```STDOUT
+--------+---------+------------------------+-------------------------------------------------+-----------------+-----------+
|  NAME  |  STATE  |          IPV4          |                      IPV6                       |      TYPE       | SNAPSHOTS |
+--------+---------+------------------------+-------------------------------------------------+-----------------+-----------+
| ub18vm | RUNNING | 10.208.246.36 (enp5s0) | fd42:9c64:8636:9b1f:216:3eff:feb9:5bbb (enp5s0) | VIRTUAL-MACHINE | 0         |
+--------+---------+------------------------+-------------------------------------------------+-----------------+-----------+
```

Oops, forgot to launch with VGA! Tear it down (`lxc stop ub18vm` and `lxc delete ub18vm`) and
relaunch:

```sh
lxc launch images:ubuntu/18.04 ub18gui --vm --console=vga
```

This didn't take any time to set up (a 'warm start', i.e. the image was cached this time),
but it also didn't work:

```STDOUT
Creating ub18gui                                                               
Starting ub18gui                                  
LXD automatically uses either spicy or remote-viewer when present.         
As neither could be found, the raw SPICE socket can be found at:
  spice+unix:///home/louis/snap/lxd/17299/.config/lxc/sockets/173345718.spice
```

This is because SPICE needs to be installed, we knew this!

(I had to `Ctrl` + `\` to get the process to stop, `Ctrl` + `C` wasn't enough to terminate it)

So to get that, I'll launch without the VGA console, install the required packages,
snapshot the image, and then that will launch with VGA console.

```sh
lxc stop ub18gui
lxc delete ub18gui
lxc launch images:ubuntu/18.04 ubuvm --vm
lxc exec ubuvm apt install firefox spice-client-gtk
```

- `lxc exec ubuvm which firefox` ⇒ `/usr/bin/firefox`
- `lxc exec ubuvm which spicy` ⇒ `/usr/bin/spicy`

Perfect: now we can snapshot the VM and publish it, as we did for the container.
Obviously we could do this for the new daily releases of these images, but there's
no strict need to (and we'd avoid the waiting around to 'cold start' if we didn't).

```sh
lxc snapshot ubuvm spicyubu
lxc publish ubuvm/spicyubu --alias spicy-firefox-ubuntu-vm
```

So the snapshot after the `apt get` call is named `spicyubu`, then I publish that image [locally]
as "spicy-firefox-ubuntu-vm" (matching "spicy-firefox-ubuntu" which was the same but as a container,
which I then discovered can't be used with the GUI console).

However it doesn't work!

> Error: Failed to run: zfs set volmode=dev default/virtual-machines/ubuvm.block@snapshot-spicyubu:
> cannot set property for 'default/virtual-machines/ubuvm.block@snapshot-spicyubu': this property
> can not be modified for snapshots

It's not clear if ZFS is supported on my operating system... I read that it was but it appears that
actually it's only since Ubuntu 19.2 and [still experimental in 20](https://ubuntu.com/blog/zfs-focus-on-ubuntu-20-04-lts-whats-new).
BTRFS is definitely available on my machine (it's a shell command).

At this point I want to delete everything in the storage pool (I don't want to end up with untracked
storage somehow or preventing it from being freed up), by running `lxc list containername` and `lxc stop`/`lxc
delete containername` to remove any running containers/VMs, then the same with `lxc image list`
and `lxc image delete imagename` or using the `FINGERPRINT` rather than the `ALIAS` if they didn't
have a name (like "spicy-firefox-ubuntu")

- It doesn't seem like I can delete anything in `lxc network list` so I'll just avoid making a new
  bridge when I re-init

After that's done, once again I clear the default storage and re-run the `lxd init`,
this time choosing BTRFS storage.

```sh
printf 'config: {}\ndevices: {}' | lxc profile edit default
lxc storage delete default
```
⇣
```STDOUT
Storage pool default deleted
```

and then `lxd init`:

```STDOUT
Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: 
Name of the new storage pool [default=default]: 
Name of the storage backend to use (dir, lvm, zfs, ceph, btrfs) [default=zfs]: btrfs
Create a new BTRFS pool? (yes/no) [default=yes]: 
Would you like to use an existing empty disk or partition? (yes/no) [default=no]: 
Size in GB of the new loop device (1GB minimum) [default=30GB]: 
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: no
Would you like to configure LXD to use an existing bridge or host interface? (yes/no) [default=no]:
yes
Name of the existing bridge or host interface: lxdbr0
Would you like LXD to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] 
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]:
```

Everything now seems to be working, so let's try again!

```sh
lxc launch images:ubuntu/18.04 ubuvm --vm
lxc exec ubuvm apt install firefox spice-client-gtk
```

It seems to be a good sign that this image takes a while to download, as it means
the cache is gone, which (I believe) means that the storage pool was properly
deleted and replaced by the BTRFS storage pool (which hopefully will work!)

and once again publish it, and this time it works:

```sh
lxc snapshot ubuvm spicyubu
lxc publish ubuvm/spicyubu --alias spicy-firefox-ubuntu-vm
```
⇣
```STDOUT
Instance published with fingerprint: 4bad808...
```

So that means I can delete the VM and create a new one from this VM image
in VGA console!

```sh
lxc stop ubuvm
lxc delete ubuvm
lxc launch spicy-firefox-ubuntu-vm ub18gui --vm --console=vga
```

This gives an error but seems to work

> (spicy:2118): dbind-WARNING **: 18:32:10.783: Couldn't register with accessibility bus: Did not
> receive a reply. Possible causes include: the remote application did not send a reply, the message
> bus security policy blocked the reply, the reply timeout expired, or the network connection was
> broken.  
> `** Message: 18:32:12.173: main channel: opened`

Then I can't log in (password is not given?) but I do see the GUI.

I retry with Ubuntu 20.04 next

```sh
lxc launch images:ubuntu/focal ubu20vm --vm
lxc exec ubu20vm apt install firefox spice-client-gtk
lxc snapshot ubu20vm spicyubu20
lxc publish ubu20vm/spicyubu20 --alias spicy-firefox-ubuntu20-vm
lxc stop ubu20vm
lxc delete ubu20vm
lxc launch spicy-firefox-ubuntu20-vm ub20ui --vm --console=vga
```

...at this point I get informed the BTRFS filesystem is out of space!

You can probably inspect this by mounting the image at `/var/snap/lxd/common/lxd/disks`
but I'm not sure and am just going to use the one I set up already.

In the meantime, Stéphane Graber replied to my query about passwords:

> Our images never have accounts setup with passwords.
>
> You have two ways to set passwords up:
>
> - Use a cloud variant of the image and pass it some cloud-init user data
> - With any image, use `lxc exec NAME -- passwd ubuntu` to set a password on the `ubuntu` user (or any
>   other user you may want to get login access to)

```sh
lxc delete ub18gui
lxc launch spicy-firefox-ubuntu-vm ub18gui --vm
lxc exec ub18gui -- passwd ubuntu
```

I don't get as far as setting the password however as there's an error: `lxd-agent` is not
installed. The [Arch wiki](https://wiki.archlinux.org/index.php/LXD#lxd-agent_inside_a_virtual_machine)
mentions this happening and suggests you `sudo -i` in, then:

```sh
root@v1:~# mount -t 9p config /mnt/
root@v1:~# cd /mnt/
root@v1:/mnt# ./install.sh 
Created symlink /etc/systemd/system/multi-user.target.wants/lxd-agent.service →
/lib/systemd/system/lxd-agent.service.
Created symlink /etc/systemd/system/multi-user.target.wants/lxd-agent-9p.service →
/lib/systemd/system/lxd-agent-9p.service.

LXD agent has been installed, reboot to confirm setup.
To start it now, unmount this filesystem and run: systemctl start lxd-agent-9p lxd-agentroot@v1:~#
mount -t 9p config /mnt/
root@v1:~# cd /mnt/
root@v1:/mnt# ./install.sh 
Created symlink /etc/systemd/system/multi-user.target.wants/lxd-agent.service →
/lib/systemd/system/lxd-agent.service.
Created symlink /etc/systemd/system/multi-user.target.wants/lxd-agent-9p.service →
/lib/systemd/system/lxd-agent-9p.service.

LXD agent has been installed, reboot to confirm setup.
To start it now, unmount this filesystem and run: systemctl start lxd-agent-9p lxd-agent
```

I'm going to start afresh and see if I can `exec` inside the original VM to change password,
before I modify it with `apt` this time.

```sh
lxc delete ub18gui
lxc image delete spicy-firefox-ubuntu-vm
```

---

- To get started, I watched Stephane Graber's [2015 talk](https://www.youtube.com/watch?v=yEr_EIZG0ZM)
  "An introduction to LXD, the container lighter-visor" (a lot of this is adapted from that)
  - The name "lighter-visor" is a pun on hypervisor which is another word for VMM [Virtual Machine Manager],
    the "lighter" part is about containers being lightweight.
- Also read his blog category [LXD](https://stgraber.org/category/lxd/)

## Some blog readings

- [Here](https://stgraber.org/2015/04/21/lxd-getting-started/) in 2015 he talks about how it relates to docker etc.
- [Here](https://stgraber.org/2017/03/21/cuda-in-lxd/) in 2017 he talks about putting a GPU in a LXD container
