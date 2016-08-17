Background: see {{spin-systems/flow : : [Literature-imaging](https://github.com/spin-systems/flow/wiki/Literature-imaging)}}

:hatching_chick: [eidetic 1](https://github.com/lmmx/queck/wiki/egg:-eidetic-1)

- Rendering PDF to image is easy (scraping can wait: imaging first and foremost!)

## Solutions

- from first thread I read, considering '[sejda](http://www.sejda.org/) console', has `pdftojpeg` function (but needs Java)
  - [imagemagick](http://www.imagemagick.org/script/index.php) can do this too

### imagemagick readings

- [__1__](http://bertanguven.com/faster-conversions-from-pdf-to-pngjpeg-imagemagick-vs-ghostscript) 
`gs` handles the processing of PDFs for `imagemagick`
  > ImageMagick loads the entire pdf into the memory before process it. On the other hand ghostscript has the capability of processing 1 page at time which reduces the load on hardware by a lot. Here is a great article about that i used as a reference in this testing.

  - NB code has source to try it out, `gs` benchmarks [on 8GB RAM] ~3-4x faster than `convert`

- [__2__](http://stackoverflow.com/questions/6605006/convert-pdf-to-image-with-high-resolution)
Stack Overflow: _Convert PDF to image with high resolution_
  > However, it would be harder to do your trimming and sharpening using gs, so, …, YMMV [_Your Mileage May Vary_]!

- [__3__](http://www.imagemagick.org/discourse-server/viewtopic.php?t=16045) complaints on conversion quality

- [__4__](https://aleksandarjakovljevic.com/convert-pdf-images-using-imagemagick/) CLI example

- [__5__](http://stackoverflow.com/questions/2869908/convert-pdf-to-png-using-imagemagick) more tips via S.O

- [__6__](http://askubuntu.com/questions/50170/how-to-convert-pdf-to-image) more tips if needed via AskUbuntu

- [__7__](http://rafaelsteil.com/converting-multiple-pdf-files-into-jpg-using-imagemagick/) + note on batch

- [__8__](http://www.ocsmag.com/2015/07/04/script-fu-converting-pdfs-to-pretty-previews-with-imagemagick/) nice visual explanation of flags etc

### "Best current tools for working with PDF files in Python?"

[2015 thread](https://www.reddit.com/r/Python/comments/2x7yxy/best_current_tools_for_working_with_pdf_files_in/)

- Furthermore...
  - [top answer](https://www.reddit.com/r/Python/comments/2x7yxy/best_current_tools_for_working_with_pdf_files_in/coxwy6s) is some Windows/Java tool...
  - [told](https://www.reddit.com/r/Python/comments/2x7yxy/best_current_tools_for_working_with_pdf_files_in/coy5943) do not use Reportlab to just read PDFs