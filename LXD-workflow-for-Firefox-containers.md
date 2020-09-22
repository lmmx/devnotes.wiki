Some useful aliases I've set up following some of the examples at
https://blog.simos.info/using-command-aliases-in-lxd-to-exec-a-shell

The workflow I have in mind goes like this:

1. launch a new container from a template
2. drop into a login shell for the newly launched container
3. start a Firefox process within the container [unconnected to any existing one(s)
  running in any other running containers]
  - ...surf the web, open a few tabs/windows to be revisited...
4. snapshot the container state
5. store this snapshot as a local image
6. discard (stop and delete) the container instance
  - ...freeing the CPU up from running the container and making it clear (by being an image)
    that this task is not active...
7. relaunch the local image as a container instance
8. (repeat step 2) drop into a login shell...
9. (repeat step 3) start Firefox...
  - the windows and tabs will be restored from their saved state
  - ...surf the web...
10. either:
  - if unfinished (loop back to step 4) publish a snapshot image locally again
  - else if finished (repeat step 6) discard [stop and delete] the container instance
11. delete the outdated image (which was relaunched in step 7)

```sh
lxc kindle ffx-mysesh # 1: launch a new container from the template
lxc login ffx-mysesh # 2: drop into a login shell for the newly launched container
firefox -no-remote & # 3

# ...surfing the web until finished for this session

lxc snapshot ffx-mysesh paused # 4: snapshot the container state
lxc publish ffx-mysesh/paused --alias my_stored_sesh # 5: store the snapshot as a local image
lxc delete -f ffx-mysesh # stop and delete # 6: discard (stop and delete) the container instance

# ... some time passes until I want to revisit the session
lxc launch my_stored_sesh --profile default --profile x11 --profile pa ffx-mysesh # 7: relaunch
lxc login ffx-mysesh # 8: (repeat step 2) drop into a login shell for the restored container
firefox -no-remote & # 9

# then IF UNFINISHED: loop back to step 4
lxc snapshot ffx-mysesh paused2 # 10a: (4 rep) 
lxc publish ffx-mysesh/paused2 --alias my_stored_sesh2 # 10b: (5 rep) store snapshot as local image

# else IF FINISHED: (repeat step 6) discard (stop and delete) the container instance
lxc delete -f ffx-mysesh

# but either way delete the outdated image (which was relaunched in step 7)
lxc image delete my_stored_sesh # 11: delete the outdated image
```

- N.B. only images can have underscores in their names, containers can't

The only downside is that since aliases take all arguments (as `@ARGS@`) the final
command cannot be simplified using an alias, because the container being launched
(e.g. `my_stored_sesh`) is not adjacent in the command to the name being assigned
to the newly launched container (e.g. `ffx-mysesh`)

The two `lxc` aliases which can be made to assist [and used in the code demo above] are:

- `kindle`
- `login`

These are documented below.

## kindle

```sh
lxc alias add kindle 'launch ffx_template --profile default --profile x11 --profile pa'
```

- Usage: `lxc kindle ffx4`
  - Initiates a Firefox-capable Ubuntu container named `ffx4`

## login

```sh
lxc alias add login 'exec @ARGS@ -- sudo --user ubuntu --login'
```

Usage:

```sh
lxc login ffx4
```
