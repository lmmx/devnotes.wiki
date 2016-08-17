Background: see {{spin-systems/flow : : [Literature-imaging](https://github.com/spin-systems/flow/wiki/Literature-imaging)}}

## Response

- Rendering PDF to image is easy (scraping can wait: imaging first and foremost!)

### Solutions

- from first thread I read, considering '[sejda](http://www.sejda.org/) console', has `pdftojpeg` function (but needs Java)
  - [imagemagick](http://www.imagemagick.org/script/index.php) can do this too

#### imagemagick readings

- [__1__](http://bertanguven.com/faster-conversions-from-pdf-to-pngjpeg-imagemagick-vs-ghostscript) `gs` handles the processing of PDFs for `imagemagick`
  > ImageMagick loads the entire pdf into the memory before process it. On the other hand ghostscript has the capability of processing 1 page at time which reduces the load on hardware by a lot. Here is a great article about that i used as a reference in this testing.

  - NB code has source to try it out, `gs` benchmarks [on 8GB RAM] ~3-4x faster than `convert`

#### "Best current tools for working with PDF files in Python?"

[2015 thread](https://www.reddit.com/r/Python/comments/2x7yxy/best_current_tools_for_working_with_pdf_files_in/)

- Furthermore...
  - [top answer](https://www.reddit.com/r/Python/comments/2x7yxy/best_current_tools_for_working_with_pdf_files_in/coxwy6s) is some Windows/Java tool...
  - [told](https://www.reddit.com/r/Python/comments/2x7yxy/best_current_tools_for_working_with_pdf_files_in/coy5943) do not use Reportlab to just read PDFs