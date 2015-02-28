An example of an Rmarkdown YAML header which threads together a document from component Rmarkdown subsections:

<pre>---
title: "Multi-part analysis"
knit: (function(inputFile, encoding) { for (section in list.files(pattern="analysis-part-.*?.Rmd")) { rmarkdown::render(section, encoding = "UTF-8", quiet=TRUE) }; rmarkdown::render(input = inputFile, encoding = encoding, output_file = paste0(dirname(inputFile),'/README.md')) })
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
---</pre>

* The `title:` field becomes a top-level header (`#`) in the output markdown
* The `knit:` field ([a currently undocumented hook](https://github.com/rstudio/rmarkdown/issues/277)) replaces `rmarkdown::render` with a custom function specifying parameters for the rendering:

```r
(
function(inputFile, encoding) {
  for (section in list.files(pattern="analysis-part-.*?.Rmd")) {
    rmarkdown::render(section, encoding = "UTF-8", quiet=TRUE)
  };
  rmarkdown::render(input = inputFile, encoding = encoding,
                    output_file = paste0(dirname(inputFile),'/README.md'))
})
```

  * firstly the Rmd subsection files are rendered into markdown files of the same name and included after the body of the first file (Header_example.Rmd), the quiet parameter stops the "Output created..." message which triggers the RStudio preview (and you don't want to see these intermediate files)
  * after these are processed in the for loop, the final README markdown file is rendered, and previewed.
* All Rmd files can contain output headers (the constituent files with only the output:md_document:variant field) to specify 

Figuring this out reminded me of [a Software Carpentry video](http://youtu.be/Kfv12q28bQM?t=2m32s) on using makefiles for reproducible research, and it's with that style of setup in mind I'm documenting this for my own(/perhaps other researchers') use :octocat:

The example above is to create a `README.md` file suitable for display in a standard GitHub repo (though it's not really a good idea to have sprawling READMEs) it could just as easily be `paper.pdf`:

![](https://pbs.twimg.com/media/Bt8dgH-CQAEYNzy.png)
> [via Software Carpentry](http://youtu.be/Kfv12q28bQM?t=2m32s)