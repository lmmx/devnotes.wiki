* Installing [vim r-plugin](http://www.vim.org/scripts/script.php?script_id=2628) requires a version of [Vim compiled with `+libcall`, `+clientserver` and `+conceal` features](http://www.lepem.ufc.br/jaa/r-plugin.html#r-plugin-installation)
* My version lacks the +clientserver option (as previewed with `:version` in normal mode or `vim --version`) so I'll have to rebuild it from source
* There's an example of doing this [on StackOverflow here](http://unix.stackexchange.com/questions/2807/why-does-my-vim-7-3-compile-fail-to-include-clientserver)
* A [Knitr issue thread](https://github.com/yihui/knitr/issues/252) details the task too

```bash
sudo apt-get install libncurses5-dev libgnome2-dev libgnomeui-dev \
libgtk2.0-dev libatk1.0-dev libbonoboui2-dev \
libcairo2-dev libx11-dev libxpm-dev libxt-dev
```

`...`

```bash
~ $ sudo apt-get build-dep vim-gnome
```

```
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Picking 'vim' as source package instead of 'vim-gnome'
E: Unable to find a source package for vim
```