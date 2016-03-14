```
convert -channel RGB -compress None 4b_edit.jpg bmp:- | potrace -s - -o 4b.svg
```