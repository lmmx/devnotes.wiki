An example of an Rmarkdown YAML header which threads together a document from component Rmarkdown subsections:

```YAML
---
title: "Multi-part analysis"
knit: (function(inputFile, encoding) { for (section in list.files(pattern="analysis-part-.*?.Rmd")) { rmarkdown::render(section, encoding = "UTF-8", quiet=TRUE) }; rmarkdown::render(inputFile, encoding = encoding, output_file = paste0(dirname(inputFile),'/README.md')) })
output:
  md_document:
    variant: markdown_github
    includes:
      after_body: [
        analysis-i.md,
        analysis-ii.md,
        analysis-iii.md
      ]
    toc: true
    toc_depth: 2
---
```

* The `title:` field becomes a top-level header (`#`) in the output markdown
* The `knit:` field ([a currently undocumented hook](https://github.com/rstudio/rmarkdown/issues/277)) replaces `rmarkdown::render` with a custom function specifying parameters for the rendering.

  Yes, it has to be a one-liner unless you have your own R package [with the function exported to the namespace] to source it from, as `package::function`. Here's the above function more clearly laid out:
  ```r
(
function(inputFile, encoding) {
  for (section in list.files(pattern="analysis-part-.*?.Rmd")) {
    rmarkdown::render(section, encoding = "UTF-8", quiet=TRUE)
  };
  rmarkdown::render(inputFile, encoding = encoding,
                    output_file = paste0(dirname(inputFile),'/README.md'))
})
```

  * firstly every section's Rmarkdown file is rendered into markdown [with the [same name by default](https://github.com/rstudio/rmarkdown/blob/4c8b860f276bcceb9fe10722544ee189d1ae7548/R/render.R#L160-L162)] and included after the body of the first file (Header_example.Rmd), the quiet parameter stops the "Output created..." message which triggers the RStudio preview (and you don't want to see these intermediate files)
  * after these are processed in the for loop, the final README markdown file is rendered, and previewed.
* All Rmd files here contain headers (the constituent files having only the `output:md_document:variant` field)

## Alternative modular setup

One of the problems custom knit functions can also solve is the time it takes for large manuscripts to compile.

*E.g.*, if using `[knitcitations](https://github.com/cboettig/knitcitations)` each reference is obtained even where the bibliographic metadata has already been downloaded. Along with generating individual figures etc., the time to 'compile' an Rmarkdown document scales exorbitantly.

A modular structure is the only rational way of doing this - allowing changes to be previewed with a reasonable waiting time. A 'main' knit function as above would lack the first step of compiling each `.Rmd` ⇒ `.md`), so that `.md` files would just be `included` (instantly).

```YAML
knit: rmarkdown::render(inputFile, encoding = encoding, output_file = paste0(dirname(inputFile),'/README.md')) })
```

Much more sensibly, only the edited Rmarkdown component file (subsection) need be re-processed, *e.g.* have all its references and figures generated.

The component files in this case could have custom knit hooks:

<pre>---
knit: (function(inputFile, encoding) { rmarkdown::render(inputFile, encoding = encoding, quiet=TRUE) })
output:
  md_document:
    variant: markdown_github
---</pre>

Figuring this out reminded me of [a Software Carpentry video](http://youtu.be/Kfv12q28bQM?t=2m32s) on using makefiles for reproducible research, and it's with that style of setup in mind I'm documenting this for my own(/perhaps other researchers') use :octocat:

The example above is to create a `README.md` file suitable for display in a standard GitHub repo (though it's not really a good idea to have sprawling READMEs) it could just as easily be `paper.pdf`:

![](https://pbs.twimg.com/media/Bt8dgH-CQAEYNzy.png)
> [via Software Carpentry](http://youtu.be/Kfv12q28bQM?t=2m32s)