> <small>*The following notes accompany a blog post I've written on this undocumented RStudio/[`rmarkdown`](https://github.com/rstudio/rmarkdown) feature which may be more explanatory:*
>
> * *[One weird trick to compile multipartite dynamic documents with Rmarkdown](http://biochemistri.es/one-weird-rmd-trick)*
>
> *...and another on my current 'modular' code notebook:*
>
> * [*A modular Rmarkdown workbook in action*](http://biochemistri.es/modular-workbook)</small>

An example of an Rmarkdown YAML header which threads together a document from component Rmarkdown subsections:

```YAML
---
title: "Multi-part analysis"
knit: (function(inputFile, encoding) { for (section in list.files(pattern="analysis-part-.*?.Rmd")) { rmarkdown::render(section, encoding = encoding, quiet=TRUE) }; rmarkdown::render(inputFile, encoding = encoding, output_file = paste0(dirname(inputFile),'/README.md')) })
output:
  md_document:
    variant: markdown_github
    includes:
      after_body: [
        analysis-part-i.md,
        analysis-part-ii.md,
        analysis-part-iii.md
      ]
---
```

* The `title:` field becomes a top-level header (`#`) in the output markdown
* The `knit:` field ([a currently undocumented hook](https://github.com/rstudio/rmarkdown/issues/277)) replaces `rmarkdown::render` with a custom function specifying parameters for the rendering.

  Yes, unfortunately it has to be a huge one-liner unless you have your own R package [with the function exported to the namespace] to source it from (as `package::function`). Here's the above more clearly laid out:
  ```r
(
function(inputFile, encoding) {
  for (section in list.files(pattern="analysis-part-.*?.Rmd")) {
    rmarkdown::render(section, encoding = encoding, quiet=TRUE)
  };
  rmarkdown::render(inputFile, encoding = encoding,
                    output_file = paste0(dirname(inputFile),'/README.md'))
})
```

  * Firstly, every section's Rmarkdown file is rendered into markdown [with the [same name by default](https://github.com/rstudio/rmarkdown/blob/4c8b860f276bcceb9fe10722544ee189d1ae7548/R/render.R#L160-L162)]
    * Each of these files are 'included' after the 'body' (*cf.* the header) of this README, if they're in the `includes: after_body:[...]` list.
    * The `quiet=TRUE` parameter silences the standard "Output created: ..." message following `render()` which would trigger the RStudio file preview — presumably not wanting to see intermediate markdown.
  * After component files are processed in the for loop, the final README markdown is rendered ('includes' appends their processed markdown contents), and this full document is previewed.
* All Rmd files here contain a YAML headers, the constituent files having only the `output:md_document:variant` field:
  ```YAML
---
output:
  md_document:
    variant: markdown_github
---
```

  ...before their sub-section contents:

  ```
## Part 1: Comparison of cancer types surveyed

Comparing cancer types in this paper to CRUK's most up to date prevalence statistics ([February 4th 2015](http://dx.doi.org/10.1038/bjc.2014.606)).
```

## Alternative modular setup

One of the problems custom knit functions can also solve is the time it takes for large manuscripts to compile.

*E.g.*, if using [`knitcitations`](https://github.com/cboettig/knitcitations), each reference is downloaded even if the bibliographic metadata has already been obtained. Along with generating individual figures etc., the time to 'compile' an Rmarkdown document can therefore scale exorbitantly when writing a moderately sized document, breaking the proper flow of writing and review.

A modular structure is the only rational way of doing this, but isn't described anywhere for Rmarkdown's dynamic documents.

A 'main' knit function as above would lack the first step of compiling each `.Rmd` ⇒ `.md`), so that `.md` files would just be `included` (instantly):

```YAML
knit: rmarkdown::render(inputFile, encoding = encoding, output_file = paste0(dirname(inputFile),'/README.md')) })
```

Much more sensibly, the edited Rmarkdown component files (subsections) wouldn't need to be re-processed, *e.g.* have all references and figures generated - this would be done per file, each one with custom `knit:` hooks:

```YAML
---
knit: (function(inputFile, encoding) { rmarkdown::render(inputFile, encoding = encoding, quiet=TRUE) })
output:
  md_document:
    variant: markdown_github
---
```

The idea would be to follow what [this Software Carpentry video](http://youtu.be/Kfv12q28bQM?t=2m32s) describes re: makefiles for reproducible research papers.

The example above creates a `README.md` file suitable for display in a standard GitHub repo (though it's not really a good idea to have sprawling READMEs). It could just as easily be tweaked to give a `paper.pdf`, using a PDF YAML header instead for the final `.md` ⇒ `.pdf` step.

![](https://pbs.twimg.com/media/Bt8dgH-CQAEYNzy.png)
> [via Software Carpentry](http://youtu.be/Kfv12q28bQM?t=2m32s)

For what it's worth, my current YAML header for a manuscript in PDF is:

```YAML
---
bibliography: references.bib
mainfont: Arial
output:
  pdf_document:
    latex_engine: xelatex
---
```

... and in the top matter (after the YAML, before the markdown, for the LaTeX engine & R):

```latex
`\fontsize{10}{16}`
`r library(knitr)`
`r library(knitcitations)`
`r options("citation_format" = "pandoc")`
```

The way to provide titles programmatically for primary and secondary level headings is to put these at the top of the Rmarkdown body:

The way to provide titles programmatically for primary and secondary level headings is to put these at the top of the Rmarkdown body:

<pre>```{r echo=FALSE, results='asis', comment=''}
cat("#", rmarkdown::metadata$title)
```</pre>

<pre>```{r echo=FALSE, results='asis', comment=''}
cat("##", rmarkdown::metadata$title)
```</pre>

*etc.*

* A little proof of concept one-click-knit Rmarkdown repo I've made from this is [here](https://github.com/lmmx/tomasetti-vogelstein-2015). All code is self-contained in the documents, and all the documents get sewn together when the main 'Analysis.Rmd' is 'knitted' (from within the documents sub-directory until I start using Konrad Rudolph's [modules](https://github.com/klmr/modules/) package).

  The analysis is a brief first time use of `dplyr`, and cross-references cancers in the recent Tomasetti & Vogelstein 'bad luck' paper in *Science* against Cancer Research UK's published prevalence statistics.

* One further thing you can do here is pre-process the Rmarkdown with `brew`, as in [this example](http://stackoverflow.com/a/23458768/2668831), to programmatically set YAML headers, *e.g.* to dynamically pass a list of files to the `include: after_body:` field with something like
  ```YAML
  includes: 
    after_body: <%= paste('[',paste(list.files(pattern = "analysis-part-*.md"), collapse=','),']') %>
  ```
  
  (or something similar to generate the expected format). A commenter on my GitHub wiki has suggested ending the 'main' document with a code chunk `{r child: list.files(...)}` as an alternative to `brew` - see [here](https://github.com/lmmx/devnotes/issues/1).

* See also: [this post describing my current workbook](http://biochemistri.es/modular-workbook) (not currently shareable in its entirety), which writes a fresh YAML header for the final HTML output programmatically, and compiles this one last time as Rmarkdown.

[![](https://40.media.tumblr.com/fc1546c324aadf70c858c25fa7a88fdb/tumblr_nkp46iGOTm1styhl4o4_r1_1280.png)](http://biochemistri.es/modular-workbook)
[![](http://40.media.tumblr.com/844f124310d8b3b05d6a64d4d8e2e04a/tumblr_nkp46iGOTm1styhl4o3_1280.png)](http://biochemistri.es/modular-workbook)