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

- [ ] Switch from script editor to UI menu
- [ ] Remove hard-coded folder ID (look at what other forks did to use currently active doc within UI)
- [ ] `<h6>` tags to be interpreted as `> <sub>` for my own wayward formatting aims
- [ ] \(Option to) view output markdown in browser rather than saving/emailing
- [ ] Publish to the Chrome web store (NB guidelines state )
     <pre><a href="https://developers.google.com/apps-script/add-ons/publish">The add-on must be fully functional—it can't be a “work in progress.”</a></pre>
   - see also [the guide to developing a plugin on supreetpal's fork](https://github.com/supreetpal/gdoc-markdown-converter/blob/develop/how-to-publish-google-doc-plugin.md)
- [ ] Way to add linked images (Google Docs by default converts to base64 for `![]({URL})`/`<img src="{URL}">` style images pasted in, and storing image files locally isn't er, 'scalable'. Hosting will be online anyway
- [ ] Extensible way to add classes to objects, e.g. on `<pre>` elements
- [ ] Some way to convert `<pre>` tag interior to HTML... `[This style]()` link formatting won't work within `<pre>` - Javascript post-processing?
- [ ] Extensible way to pass HTML on (markdown can mix the 2)
- [ ] Extensible way to add in DOIs
   - perhaps use in-text like `{{cite:#DOI#}}` as implemented in [this](http://hublog.hubmed.org/archives/001946.html) Google Apps script already (*or* brilliantly `{{cite:http://dx.doi.org/#DOI#}}`