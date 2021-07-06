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

- To roll back to this snapshot, run the following before proceeding from the restore point
  in the guide above:

  ```sh
  lxc stop ubu20ci
  lxc restore ubu20ci dockerubu20ci
  lxc start ubu20ci
  lxc exec ubu20ci -- sudo --user ubuntu --login
  ```

- Note: if you ever snapshot and try to rollback but get the error:

  ```
  Error: Snapshot "dockerubu20ci" cannot be restored due to subsequent snapshot(s). Set zfs.remove_snapshots to override
  ```
  
  then run `lxc storage set default volume.zfs.remove_snapshots=true` before restoring

Now the LXC container image is snapshotted at this point, install the GitHub
Actions workflow "local task runner"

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

So I can either put miniconda in the Action or just put miniconda in the local `lxc` container before running
`act`. I'll do the latter. The `setup-miniconda` docs note:

> This action sets up a Miniconda installation to use the Conda package and environment manager by
> either locating the Miniconda installation bundled with the available runners or by installing a
> specific Miniconda3 version. By default this action will also create a test environment.

- Here's the
  [list](https://github.com/actions/virtual-environments/blob/main/images/linux/Ubuntu2004-README.md)
  of pre-installed software on the 20.04 runner image
  ([via](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)


and once again clone the repo

```sh
sudo apt-get install -y git
GIT_URL="https://github.com/lmmx/range-streams" # SSH will not work without key setup
REPO_NAME="range-streams"

git clone "$GIT_URL"
cd "$REPO_NAME"
sudo act
```

and once again I got a failure, but this time it made an attempt to find a miniconda base
environment (but failed to acquire one). I was expecting the Action to install one itself
in the event of not finding one, but it just errors out. Installing it is simple though.

The aforementioned list of pre-installed software for the Actions runners mention that the
Miniconda version is 4.9.2 and the Python version is 3.8 (which is marked "latest" while
3.9 is marked "3.9").

- See the [download page](https://docs.conda.io/en/latest/miniconda.html#linux-installers)

In the `ubu20ci` container still, install miniconda:

```sh
sudo apt install -y wget
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
export CONDA=/usr/share/miniconda
sudo bash Miniconda3-latest-Linux-x86_64.sh -b -p $CONDA
$CONDA/bin/conda init
echo "export CONDA=$CONDA" >> .bashrc
echo "curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash" >> .bashrc
```

- The `act` does not persist across sessions, so just put it in the `.bashrc`?

Then exit and re-enter the container so the changes to the shell profile take effect

- It asks you to "close and re-open your current shell", you can just
  <kbd>Ctrl</kbd>+<kbd>D</kbd> out of the shell and re-run
  `lxc exec ubu20ci -- sudo --user ubuntu --login`

To get the `CONDA` environment variable in the environment you need to pass in the `--env` flag too

```sh
sudo act --env CONDA=$CONDA
```

The underlying problem here is that I've installed (mini)conda into the LXC container, and of course
it needs to run in the Docker containers (within that LXC container!). So there needs to be a step
within the Action itself, which I can control with another environment variable.

```sh
sudo act --env CONDA=$CONDA INSTALL_MINICONDA=$CONDA
```

This is going to be the "gate" to a pre-`setup-miniconda` Action (so the Action can find the
miniconda installation), which I'll call "Install miniconda".

It goes in the YAML between these two entries:

```yaml
      - uses: "actions/checkout@v2"
      - name: "Setup miniconda"
        uses: "conda-incubator/setup-miniconda@v2"
```

...making them:

```yaml
      - uses: "actions/checkout@v2"
      - name: "Install miniconda"
        run: |
          if [[ ! -z $INSTALL_MINICONDA ]]; then source tools/github/install_miniconda.sh; fi
      - name: "Setup miniconda"
        uses: "conda-incubator/setup-miniconda@v2"
```

such that calling the script at `tools/github/install_miniconda.sh` will download miniconda
when the `INSTALL_MINICONDA` environment variable is passed in to `act` with `--env`.

The `install_miniconda.sh` script is the following:

```sh
#!/usr/bin/env bash
set -ex

if [[ -z $CONDA ]]; then
  echo "Error: no CONDA environment variable is set" 1>&2
  exit 5
fi

MINICONDA_URL="https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh"
wget $MINICONDA_URL
MINICONDA_SH="Miniconda3-latest-Linux-x86_64.sh"
sudo bash $MINICONDA_SH -b -p $CONDA
rm $MINICONDA_SH # Clean up after installing
$CONDA/bin/conda init
```
