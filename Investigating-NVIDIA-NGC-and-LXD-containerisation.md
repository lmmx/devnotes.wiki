If you look back through the NGC releases, Pytorch 1.6.0 was released on 28th July 2020 and NGC release `20.07-py3` came out on the 29th July so it’s fair to assume that’ll be the corresponding version of the NGC pytorch container for 1.6.0

The URL for this is:

nvcr.io/nvidia/pytorch:20.07-py3

[Simos says](https://blog.simos.info/how-to-run-docker-in-a-lxd-container/) you can put docker in an LXD container like so:

```sh
lxc launch ubuntu:x dockerbox -c security.nesting=true
```

[I presume he then omits `lxc shell dockerbox`]

```sh
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce
sudo docker run hello-world
sudo docker run -it ubuntu bash
sudo docker run nvcr.io/nvidia/pytorch:20.07-py3
sudo docker info
```
