Alternative approach to full on containers(?) maybe just [send `SIGSTOP`](http://www.pervasivecode.com/blog/2010/04/03/unix-tip-kill-stop-and-kill-cont/) to ‘pause’ a set of processes [by process group ID](https://www.webhostinghero.com/how-to-create-a-process-group-in-linux/)

`setsid <pgid>` for each workspace then `kill -STOP <pgid>` to pause it then `kill -CONT <pgid>` to unpause)

- TODO: clarify if `setsid` is session ID (as name suggests) rather than process group id?

- [Good dive into process exploration with `ps j -A`](http://morningcoffee.io/killing-a-process-and-all-of-its-descendants.html)
  - sending a negative process value to `kill` kills that process group ID rather than the process ID
- [`pkill`](https://www.man7.org/linux/man-pages/man1/pkill.1.html) which takes `-g` argument for process group ID