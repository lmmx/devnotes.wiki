Alternative approach to full on containers(?) maybe just [send `SIGSTOP`](http://www.pervasivecode.com/blog/2010/04/03/unix-tip-kill-stop-and-kill-cont/) to ‘pause’ a set of processes [by process group ID](https://www.webhostinghero.com/how-to-create-a-process-group-in-linux/)

`setsid <pgid>` for each workspace then `kill -STOP <pgid>` to pause it then `kill -CONT <pgid>` to unpause)

- [Good dive into process exploration with `ps -j -A`](http://morningcoffee.io/killing-a-process-and-all-of-its-descendants.html)