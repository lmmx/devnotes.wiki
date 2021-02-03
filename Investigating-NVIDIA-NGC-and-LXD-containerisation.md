If you look back through the NGC releases, Pytorch 1.6.0 was released on 28th July 2020 and NGC release `20.07-py3` came out on the 29th July so it’s fair to assume that’ll be the corresponding version of the NGC pytorch container for 1.6.0

The URL for this is:

nvcr.io/nvidia/pytorch:20.07-py3

[Simos says](https://blog.simos.info/how-to-run-docker-in-a-lxd-container/) you can put docker in an LXD container like so:

```sh
lxc launch ubuntu:x dockerbox -c security.nesting=true
```

- This image is "ubuntu 16.04 LTS"

[I presume he then omits `lxc shell dockerbox`]

```sh
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce
```

At this point you might want to open another terminal to save the progress so far with a snapshot
(note: you can't do this from within the `dockerbox` instance, obviously)

```sh
lxc snapshot dockerbox docker-ready
lxc publish dockerbox/docker-ready --alias ubudocker
```

- N.B. `publish` is a 'local' action, it doesn't go online, just your images (shown by `lxc image list`)

However from what I can see this will default to VFS storage which is what LXD calls directory-based
storage (very slow!). Instead we want to use the
[ZFS storage driver](https://docs.docker.com/storage/storagedriver/zfs-driver/),
just like the host LXD container is using.

This is mentioned at the end of Simos's blog post:

> An issue here is that the Docker storage driver is vfs, instead of aufs or overlay2. The Docker
> package in the Ubuntu repositories (name: docker.io) has modifications to make it work better with
> LXD. There are a few questions here on how to get a different storage driver and a few things are
> still unclear to me.

So we also want to add

```sh
apt install docker.io
```

> Recommends: ca-certificates, cgroupfs-mount | cgroup-lite, git, pigz, ubuntu-fan, xz-utils,
> apparmor
> Suggests: aufs-tools, btrfs-progs, debootstrap, docker-doc, rinse, zfs-fuse | zfsutils

Stop docker

```sh
service docker stop
```

Then I was expecting to just create (or edit) the JSON file at `/etc/docker/daemon.json` to be:

```json
{
  "storage-driver": "zfs"
}
```

And restart (`service docker start`) - however this didn't work, the engine wouldn't start.

I came across
[this](https://discuss.linuxcontainers.org/t/unable-to-install-docker-io-ubuntu-repo-on-privileged-lxd-container-v3-4/2659/2)
which links to [this issue on LXD](https://github.com/lxc/lxd/issues/2305) which culminates in
user mlow saying

> I was able to get the zfs backend working inside a zfs-backed LXD container without any obvious
> ill-effects...
> 
> The LXD container must be privileged, then simply having the device:
> 
>    dev-zfs:
>      mode: "0666"
>      path: /dev/zfs
>      type: unix-char
> 
> Will get things going - docker creates its new datasets relative to the LXD container's root
> dataset:
> 
> ...However, I think it's better to create a dedicated dataset for docker. It needs to be mounted
> somewhere on the host (I'm using `/data/docker` for this example), and then passed through to the
> LXD container. Then LXD's ZFS tree doesn't get messed up by docker:
>
>    var-lib-docker:
>      path: /var/lib/docker
>      source: /data/docker
>      type: disk

(This is an example [YAML preseed file](https://linuxcontainers.org/lxd/docs/master/preseed))

```yaml
var-lib-docker:
  path: /var/lib/docker
  source: /data/docker
  type: disk
```

This would then let you use it as the `--preseed` argument for a brand new LXD setup, but since
I've already set up LXD I risk overwriting my config by doing so.

Stephane Graber then chimes in

> The latter is very much preferred especially from a security standpoint :)
>
> You can do it all through LXD by creating a second storage pool using any of the supported backends
> except for ZFS.
>
>  - `lxc storage create docker dir`
>  - `lxc storage volume create docker my-container`
>  - `lxc config device add my-container docker disk pool=docker source=my-container path=/var/lib/docker`

Note that he uses `dir` (equivalent to VFS) type storage which you **don't** want, but he says it has to be "any
supported backend except for ZFS" e.g. BTRFS would work (here `dockerbox4` is a container I've
freshly created which is now running)

```sh
lxc storage create docker btrfs
lxc storage volume create docker dockerbox4
lxc config device add dockerbox4 docker disk pool=docker source=dockerbox4 path=/var/lib/docker
```
⇣
```STDOUT
Storage pool docker created
Storage volume dockerbox4 created
Device docker added to dockerbox4
```

Then you again `service docker stop` and create (or edit) the JSON file at `/etc/docker/daemon.json` to be:

```json
{
  "storage-driver": "btrfs"
}
```

and this time `service docker start` works!

`docker info` now shows that the LXD container has BTRFS storage

Again you might want to save the progress so far with a snapshot

```sh
lxc snapshot dockerbox4 docker-btrfs
lxc publish dockerbox4/docker-btrfs --alias ubudockerbtrfs
```
---

Then the rest of Simos's example was:

```sh
sudo docker run hello-world
sudo docker run -it ubuntu bash
```

so this is where you want to `run` or `pull` the NGC image.

The [guide](https://ngc.nvidia.com/setup/installers/cli) for NGC CLI client setup
([via](https://docs.nvidia.com/ngc/ngc-overview/index.html#installing-ngc-catalog-cli)) says to run:

```sh
apt install unzip
wget -O ngccli_cat_linux.zip https://ngc.nvidia.com/downloads/ngccli_cat_linux.zip && unzip -o ngccli_cat_linux.zip && chmod u+x ngc
md5sum -c ngc.md5
echo "export PATH=\"\$PATH:$(pwd)\"" >> ~/.bash_profile && source ~/.bash_profile
ngc config set
```

The defaults are:

```
Enter API key [no-apikey]. Choices: [<VALID_APIKEY>, 'no-apikey']: 
Enter CLI output format type [ascii]. Choices: [ascii, csv, json]: 
Successfully saved NGC configuration to /root/.ngc/config
```

I recommend you take the steps to register for NGC and [get an API key](https://docs.nvidia.com/ngc/ngc-overview/index.html#generating-api-key)
(I may be imagining it, but I got the impression while staring at `iftop` that the pull was faster when signed in).

Again you might want to save the progress so far with a snapshot

```sh
lxc snapshot dockerbox4 docker-ngc
lxc publish dockerbox4/docker-ngc --alias ubu16ngc
```

---

You should now get a result from `ngc --version` like "NGC Catalog CLI 1.26.0"

and be able to run

```sh
ngc registry image pull nvcr.io/nvidia/pytorch:20.07-py3
```

- (It's clear from the output that this is just a wrapped `docker pull`)

Without going through the extra steps to use a proper storage driver, the download speed for this
`pull` was being rate limited by the file write speed, and then once complete there was an error
(and no image saved) along the lines of 'out of memory' (even though sufficient memory had been
allocated, in theory). Don't use directory storage drivers for multi-GB images!

In this case, [the PyTorch image](https://ngc.nvidia.com/catalog/containers/nvidia:pytorch) is almost 6 GB,
and the download speed is an order of magnitude higher with BTRFS. Phew!

In this case I expect the container image to correspond to PyTorch 1.6.0,
and can also pull it via docker

```sh
sudo docker pull nvcr.io/nvidia/pytorch:20.07-py3
sudo docker info
```

You could then re-snapshot this as `ubu_pytorch_1_6` to save the image (bearing in mind docker
pull takes quite a while)
