The forks that didn't just fail with the same off-by-1 in [initial attempt](https://github.com/lmmx/devnotes/wiki/gdocs2md-debugging%3A-ital.-and-bold-links-mangled%2C-%2A-off-by-1/) were just tricky to set up (not necessarily a bad thing if they work)

> * [This commit](https://github.com/trepidacious/gdocs2md/commit/c72c3636f09522ee7f92be987e1033ac83bb1825) in [trepidacious's fork](https://github.com/trepidacious/gdocs2md) describes "improved handling of bold and italic formatting" (creation of a new function `processTextElement2`).
   * uses now-deprecated [`DocsList`](https://developers.google.com/apps-script/reference/docs-list/) service :expressionless: now should use [`Drive`](https://developers.google.com/apps-script/reference/drive/)
   * may still be useful...?

* [clearf's fork](https://github.com/clearf/gdocs2md) has ['big changes to conversions'](https://github.com/clearf/gdocs2md/commit/a176ca9a534963a29e92257b1bc7d27f73314aa4), 'adding files to the google directory structure' - creating a `Markdown` folder if not existing in the source document's diretory, images in a subfolder of the `markdown` folder (`document.getName()+"_images"`)
  * [Bingo](https://github.com/clearf/gdocs2md/commit/a176ca9a534963a29e92257b1bc7d27f73314aa4#diff-22699f26512f5a42cffea5f777e37110R406): `reformatted_txt.setLinkUrl(off, lastOff-1, url)` appears to be fixing the off-by-1...
  * ... but folder ID is hard-coded (for developer's Drive folder!) and after accidentally setting it up app can't access markdown folder (one was made though)

It works...?

:smile: !

Forked a new repository: [`gdocs2Rmd`](https://github.com/lmmx/gdocs2Rmd/)

## To do

[See the rOpenSci wishlist page](https://github.com/ropensci/wishlist/wiki/Google-Docs-as-Rmarkdown-writing-GUI#to-do)