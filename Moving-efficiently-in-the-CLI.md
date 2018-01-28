Totally mindblown by this!

![](https://raw.githubusercontent.com/lmmx/shots/master/2018/Jan/moving_cli.png)

|key|result|
| - |  -   |
|`Ctrl` `A`|Move: start of line|
|`Ctrl` `E`|Move: end of line|
|`Alt` `B`|Move: start of word|
|`Alt` `F`|Move: end of word|
|`Ctrl` `B`|Move: start of word|
|`Ctrl` `F`|Move: end of word|
|`Ctrl` `W`|Delete: preceding characters in word|
|`Alt` `D`|Delete: current and following characters in word|
|`Ctrl` `U`|Delete: preceding characters of line|
|`Ctrl` `K`|Delete: current and following characters of line|

N.B. - for those using `tmux` like me, the default (I think?) keybinding for actions (e.g. changing panes) is `Ctrl` `B`, forcing you to double tap `B` to move back one character

**update** - a minority of these work in vim (`Alt` `B`, `Ctrl` `W`, and `Ctrl` `U`)

- via Clément Chastagnol's [blog post](https://clementc.github.io/blog/2018/01/25/moving_cli/)
- in turn via [How Linux Works](https://nostarch.com/howlinuxworks2)