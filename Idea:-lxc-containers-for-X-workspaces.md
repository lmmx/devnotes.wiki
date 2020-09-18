- Problem statement: X window managed workspaces share a single operating system, and when the overall load gets too high the whole [Cinnamon] workspace display system falls over, leaving you with just 4 workspaces (cramming any extra ones together)

- Solution proposal: `lxc` containers on which you run `lxc-freeze` to stop the processes of unused programs (e.g. Firefox browser windows, and associated terminal windows)

- Problems with the solution: are containers a good solution? How to move things in and out of a container (when things are processes that can be restarted simply like Firefox)? What about taking the ‘state’ with them? What about accessing files on the ‘host’ system?