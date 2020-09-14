Through reading [a guide to a new Docker container](http://www.pokutta.com/blog/pages/scip/scip-teaching.html) for teaching the SCIP optimisation libary, I learnt that

> You probably do not want to run containers as root, therefore you might want to follow [the post-install instructions](https://docs.docker.com/engine/install/linux-postinstall/)

which currently advise:

```sh
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

and then try `docker run` with your container of choice without `sudo`.