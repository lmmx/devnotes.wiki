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

Upon first running, you are advised to run `lxd init`

- To get started, watch Stephane Graber's [2015 talk](https://www.youtube.com/watch?v=yEr_EIZG0ZM)
  "An introduction to LXD, the container lighter-visor"
  - The name "lighter-visor" is a pun on hypervisor which is another word for VMM [Virtual Machine Manager],
    the "lighter" part is about containers being lightweight.
- Also read his blog category [LXD](https://stgraber.org/category/lxd/)

## Some blog readings

- [Here](https://stgraber.org/2015/04/21/lxd-getting-started/) in 2015 he talks about how it relates to docker etc.
- [Here](https://stgraber.org/2017/03/21/cuda-in-lxd/) in 2017 he talks about putting a GPU in a LXD container