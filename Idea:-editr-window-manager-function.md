* Window management function that takes a call to editR in a shell `shell 2`
  * `shell 1` is already running an editR instance
  * `shell 2`'s process is moved via `tmux` awareness and some sort of system variable/temp. file to the same terminal as `shell 1`: new shells therefore sit neatly out of the way somewhere rather than becoming increasingly disordered