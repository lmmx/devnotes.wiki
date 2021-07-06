To debug your CI locally, it can help to containerise. Here's a quick guide.

```sh
lxc launch images:ubuntu/20.04/cloud ubu20ci
lxc config set ubu20ci security.privileged true
lxc config set ubu20ci security.nesting true
lxc restart ubu20ci
lxc exec ubu20ci -- sudo --user ubuntu --login
```

To run the `.github/workflow/` folder of your repo, you'll need
[`act`](https://github.com/nektos/act) which relies on Docker,
so this'll involve putting Docker inside LXC (which is possible!)

- Any time you don't want to run a bunch of installations (especially for testing
  and experimenting) it's fine to just throw it inside a LXC container,
  which (being developed by Canonical) is very un-troublesome in my experience

First get [Docker Engine](https://docs.docker.com/engine/install/ubuntu/) for
the Ubuntu container (hint: you can copy all of the following block into a script
and run it with `sh setup.sh` then delete with `rm setup.sh`)

```sh
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update

sudo apt-get install -y docker-ce docker-ce-cli containerd.io
#VERSION_STRING=$(echo $(apt-cache madison docker-ce | head -1 | cut -d "|" -f 2))
VERSION_STRING="5:20.10.7~3-0~ubuntu-focal"
sudo apt-get install docker-ce=$VERSION_STRING docker-ce-cli=$VERSION_STRING containerd.io
```

At this point:

- `sudo docker info` should succeed
- If you omitted the `security.nesting`/`security.privileged` config at the beginning, then
  `sudo docker run hello-world` will fail with the following error:

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
b8dfde127a29: Pull complete 
Digest: sha256:9f6ad537c5132bcce57f7a0a20e317228d382c3cd61edae14650eec68b2b345c
Status: Downloaded newer image for hello-world:latest
docker: Error response from daemon: OCI runtime create failed: container_linux.go:380: starting container process caused: process_linux.go:545: container init caused: rootfs_linux.go:76: mounting "proc" to rootfs at "/proc" caused: mount through procfd: permission denied: unknown.
ERRO[0003] error waiting for container: context canceled 
```

- Ongoing thread on this bug (still updating in recent days)
  [here](https://discuss.linuxcontainers.org/t/docker-run-fails-in-container-with-security-nesting-true/11236/9)

The current resolution is the one I gave above, to enable nesting and privileged containers,
(as [described here](https://memcpy.io/running-docker-privileged-inside-of-lxc-lxd.html) but
adding the "raw.lxc" options will break it, don't follow that advice).

Optionally, snapshot the LXC container at this point (from a different terminal window,
not the one running inside the container!)

- Note: "publish" refers to your local (on-disk) image index, not anywhere online

```sh
lxc snapshot ubu20ci dockerubu20ci
lxc publish ubu20ci/dockerubu20ci --alias ubu20_docker
```

Now the LXC container image is snapshotted at this point, install the GitHub
Actions workflow "local task runner" and snapshot once again.

```sh
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```

Now the LXC container is all set up, you can put your repo in:

```sh
sudo apt-get install -y git
GIT_URL="https://github.com/lmmx/range-streams" # SSH will not work without key setup
REPO_NAME="range-streams"

git clone "$GIT_URL"
cd "$REPO_NAME"
sudo act
```

- Note: I selected the default option "Medium" on the first run,
  no other configuration was required after this

This gave me various errors (click the block below to show them)

<details><summary>Click to show errors when running act to reproduce CI locally</summary>

<p>

```
ubuntu@ubu20ci:~/range-streams$ sudo act                                                                                                                                                                                                                                                                                                                                                                                                                                                      
? Please choose the default image you want to use with act:                                                                                                                                                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
  - Large size image: +20GB Docker image, includes almost all tools used on GitHub Actions (IMPORTANT: currently only ubuntu-18.04 platform is available)                                                                                                                                                                                                                                                                                                                                     
  - Medium size image: ~500MB, includes only necessary tools to bootstrap actions and aims to be compatible with all actions                                                                                                                                                                                                                                                                                                                                                                  
  - Micro size image: <200MB, contains only NodeJS required to bootstrap actions, doesn't work with all actions                                                                                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
Default image and other options can be changed manually in ~/.actrc (please refer to https://github.com/nektos/act#configuration for additional information about file structure) Medium                                                                                                                                                                                                                                                                                                      
[CI/Build & verify package] 🚀  Start image=catthehacker/ubuntu:act-20.04                                                                                                                                                                                                                                                                                                                                                                                                                     
[CI/Python 3.8-1          ] 🧪  Matrix: map[python-version:3.8]                                                                                                                                                                                                      
[CI/Python 3.8-1          ] 🚀  Start image=catthehacker/ubuntu:act-20.04
[CI/Python 3.9-2          ] 🧪  Matrix: map[python-version:3.9]
[CI/Python 3.9-2          ] 🚀  Start image=catthehacker/ubuntu:act-20.04
[CI/Verify dev env        ] 🧪  Matrix: map[os:ubuntu-20.04]
[CI/Verify dev env        ] 🚀  Start image=catthehacker/ubuntu:act-20.04
                                                       
[CI/Python 3.9-2          ]   🐳  docker run image=catthehacker/ubuntu:act-20.04 platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[CI/Verify dev env        ]   🐳  docker run image=catthehacker/ubuntu:act-20.04 platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[CI/Python 3.8-1          ]   🐳  docker run image=catthehacker/ubuntu:act-20.04 platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[CI/Build & verify package]   🐳  docker run image=catthehacker/ubuntu:act-20.04 platform= entrypoint=["/usr/bin/tail" "-f" "/dev/null"] cmd=[]
[CI/Verify dev env        ]   🐳  docker exec cmd=[mkdir -m 0777 -p /var/run/act] user=root
[CI/Python 3.9-2          ]   🐳  docker exec cmd=[mkdir -m 0777 -p /var/run/act] user=root
[CI/Python 3.8-1          ]   🐳  docker exec cmd=[mkdir -m 0777 -p /var/run/act] user=root
[CI/Build & verify package]   🐳  docker exec cmd=[mkdir -m 0777 -p /var/run/act] user=root
[CI/Build & verify package]   🐳  docker cp src=/home/ubuntu/range-streams/. dst=/home/ubuntu/range-streams
[CI/Build & verify package]   🐳  docker exec cmd=[mkdir -p /home/ubuntu/range-streams] user=
[CI/Verify dev env        ]   🐳  docker cp src=/home/ubuntu/range-streams/. dst=/home/ubuntu/range-streams                                                                                                                                    
[CI/Verify dev env        ]   🐳  docker exec cmd=[mkdir -p /home/ubuntu/range-streams] user=                                                                                                                                                  
[CI/Python 3.8-1          ]   🐳  docker cp src=/home/ubuntu/range-streams/. dst=/home/ubuntu/range-streams                                                                                                                                    
[CI/Python 3.8-1          ]   🐳  docker exec cmd=[mkdir -p /home/ubuntu/range-streams] user=                                                                                                                                                  
[CI/Python 3.9-2          ]   🐳  docker cp src=/home/ubuntu/range-streams/. dst=/home/ubuntu/range-streams                                                                                                                                    
[CI/Python 3.9-2          ]   🐳  docker exec cmd=[mkdir -p /home/ubuntu/range-streams] user=                                                                                                                                                  
[CI/Verify dev env        ] ⭐  Run actions/checkout@v2                                                                
[CI/Verify dev env        ]   ✅  Success - actions/checkout@v2                                                        
[CI/Build & verify package] ⭐  Run Check out range-streams                                                            
[CI/Build & verify package]   ✅  Success - Check out range-streams                                                                                                                                                                            
[CI/Python 3.9-2          ] ⭐  Run actions/checkout@v2                                                                
[CI/Python 3.9-2          ]   ✅  Success - actions/checkout@v2                                                        
[CI/Python 3.8-1          ] ⭐  Run actions/checkout@v2                                                                
[CI/Python 3.8-1          ]   ✅  Success - actions/checkout@v2                                                        
[CI/Build & verify package] ⭐  Run Setup conda                                                                        
[CI/Python 3.9-2          ] ⭐  Run Setup conda                                                                        
[CI/Verify dev env        ] ⭐  Run Setup conda                                                                        
INFO[0089]   ☁  git clone 'https://github.com/s-weigand/setup-conda' # ref=v1                                                                                                                                                                  
INFO[0089]   ☁  git clone 'https://github.com/s-weigand/setup-conda' # ref=v1                                                                                                                                                                  
INFO[0089]   ☁  git clone 'https://github.com/s-weigand/setup-conda' # ref=v1                                                                                                                                                                  
[CI/Python 3.8-1          ] ⭐  Run Setup conda                                                                        
INFO[0089]   ☁  git clone 'https://github.com/s-weigand/setup-conda' # ref=v1                                                                                                                                                                  
[CI/Build & verify package]   🐳  docker cp src=/root/.cache/act/s-weigand-setup-conda@v1/ dst=/var/run/act/actions/s-weigand-setup-conda@v1/                                                                                                                                                                                                                                                                                                                                                 
[CI/Build & verify package]   🐳  docker exec cmd=[mkdir -p /var/run/act/actions/s-weigand-setup-conda@v1/] user=                                                                                                                              
[CI/Build & verify package]   🐳  docker exec cmd=[node /var/run/act/actions/s-weigand-setup-conda@v1/dist/index.js] user=                                                                                                                     
[CI/Build & verify package]   ❓  ::group::Getting original pythonLocation                                                                                                                                                                     
| [command]/usr/bin/which python                                                                                       
| /usr/local/bin/python                                                                                                
[CI/Build & verify package]   ❓  ::endgroup::                                                                         
[CI/Build & verify package]   ❓  ::group::Adding conda path to PATH                                                                                                                                                                           
| undefined                                                                                                            
[CI/Build & verify package]   ❗  ::error::The "path" argument must be of type string. Received undefined                                                                                                                                      
[CI/Build & verify package]   ❌  Failure - Setup conda                                                                
[CI/Python 3.9-2          ]   🐳  docker cp src=/root/.cache/act/s-weigand-setup-conda@v1/ dst=/var/run/act/actions/s-weigand-setup-conda@v1/                                                                                                                                                                                                                                                                                                                                                 
[CI/Python 3.9-2          ]   🐳  docker exec cmd=[mkdir -p /var/run/act/actions/s-weigand-setup-conda@v1/] user=                                                                                                                              
[CI/Python 3.9-2          ]   🐳  docker exec cmd=[node /var/run/act/actions/s-weigand-setup-conda@v1/dist/index.js] user=                                                                                                                     
[CI/Python 3.9-2          ]   ❓  ::group::Getting original pythonLocation                                                                                                                                                                     
| [command]/usr/bin/which python                                                                                       
| /usr/local/bin/python                                                                                                
[CI/Python 3.9-2          ]   ❓  ::endgroup::                                                                         
[CI/Python 3.9-2          ]   ❓  ::group::Adding conda path to PATH                                                                                                                                                                           
| undefined                                                                                                            
[CI/Python 3.9-2          ]   ❗  ::error::The "path" argument must be of type string. Received undefined                                                                                                                                      
[CI/Python 3.9-2          ]   ❌  Failure - Setup conda                                                                
[CI/Verify dev env        ]   🐳  docker cp src=/root/.cache/act/s-weigand-setup-conda@v1/ dst=/var/run/act/actions/s-weigand-setup-conda@v1/                                                                                                                                                                                                                                                                                                                                                 
[CI/Verify dev env        ]   🐳  docker exec cmd=[mkdir -p /var/run/act/actions/s-weigand-setup-conda@v1/] user=                                                                                                                              
[CI/Verify dev env        ]   🐳  docker exec cmd=[node /var/run/act/actions/s-weigand-setup-conda@v1/dist/index.js] user=                                                                                                                     
[CI/Verify dev env        ]   ❓  ::group::Getting original pythonLocation                                                                                                                                                                     
| [command]/usr/bin/which python                                                                                       
| /usr/local/bin/python                                                                                                
[CI/Verify dev env        ]   ❓  ::endgroup::                                                                         
[CI/Verify dev env        ]   ❓  ::group::Adding conda path to PATH                                                                                                                                                                           
| undefined                                                                                                            
[CI/Verify dev env        ]   ❗  ::error::The "path" argument must be of type string. Received undefined                                                                                                                                      
[CI/Verify dev env        ]   ❌  Failure - Setup conda                                                                
[CI/Python 3.8-1          ]   🐳  docker cp src=/root/.cache/act/s-weigand-setup-conda@v1/ dst=/var/run/act/actions/s-weigand-setup-conda@v1/                                                                                                                                                                                                                                                                                                                                                 
[CI/Python 3.8-1          ]   🐳  docker exec cmd=[mkdir -p /var/run/act/actions/s-weigand-setup-conda@v1/] user=                                                                                                                              
[CI/Python 3.8-1          ]   🐳  docker exec cmd=[node /var/run/act/actions/s-weigand-setup-conda@v1/dist/index.js] user=                                                                                                                     
[CI/Python 3.8-1          ]   ❓  ::group::Getting original pythonLocation                                                                                                                                                                     
| [command]/usr/bin/which python                                                                                       
| /usr/local/bin/python                                                                                                
[CI/Python 3.8-1          ]   ❓  ::endgroup::                                                                         
[CI/Python 3.8-1          ]   ❓  ::group::Adding conda path to PATH                                                                                                                                                                           
| undefined                                                                                                            
[CI/Python 3.8-1          ]   ❗  ::error::The "path" argument must be of type string. Received undefined                                                                                                                                      
[CI/Python 3.8-1          ]   ❌  Failure - Setup conda                                                                
Error: exit with `FAILURE`: 1  
```

</p>

</details>

The important error in the above was the repeated one across the different jobs (here's the first of them):

```
[CI/Build & verify package]   ❓  ::group::Adding conda path to PATH                                                                                                                                                                           
| undefined                                                                                                            
[CI/Build & verify package]   ❗  ::error::The "path" argument must be of type string. Received undefined                                                                                                                                      
```

This has been [reported already](https://github.com/s-weigand/setup-conda/issues/42) in the bug tracker,

> This action was written to run on the default Github containers which already have conda installed,
> and it uses this installation + the
> [CONDA environment variable it set](https://github.com/s-weigand/setup-conda/blob/a58eea1d630e12c02ed93a5eee8460d8bed9a823/src/conda_actions.ts#L61) to activate conda.
> 
> Your workflow on the other hand is using a
> [different container](https://github.com/kumarsuraj9450/projectsSite/blob/f6cf128e76dcd92c92925bad4892d53c0bb7177d/.github/workflows/api.yaml#L6)
> which [doesn't have conda installed and the environment variable set](https://github.com/iterative/cml/tree/master/docker), thus it fails to set the right path.
> 
> You might want to use [setup-miniconda](https://github.com/conda-incubator/setup-miniconda)
> with `miniconda-version: "latest"` instead since this will download and install miniconda in your container.

Which is not ideal, but for equal remote/local reproducibility it's a compromise I'm happy to make.
