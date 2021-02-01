Here's everything I did after installing Linux Mint 20 to customise to my liking

- Install git, xclip, [tmux](https://github.com/tmux/tmux/wiki/Installing)

```sh
sudo apt install git-all xclip tmux
```

- Mint theme:
  - Menu ⇢ Themes: Window borders = "Mint-X", Icons = "Mint-Y", Controls = "Mint-Y"

- Terminal:
  - Change the background colour to black
  - Untick "show menubar by default in new terminals" in preferences

- Firefox settings:
  - Change default search engine to DDG
  - Untick home page junk (just show search bar)
  - Untick "Ctrl + Tab cycles through tabs in recently used order"

- Git:
  - [[Regenerate SSH keys|Regenerating SSH keys on Linux]]
  - Git clone your git-versioned [dotfiles repo](https://github.com/lmmx/dotfiles) (either backed up from previous OS or on another machine)

- Conda:
  - Go [here](https://docs.conda.io/en/latest/miniconda.html) and `wget` the latest version of miniconda into your `~/Downloads` then run the shell script installer with `bash`
  - I suggest doing this after setting up your bashrc (so it writes to your bashrc file after you change it)