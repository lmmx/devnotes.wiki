Title case visual selection in vim

```vim
:s/\%V\<\(\w\)\%V/\u\1\L\2/g
```
