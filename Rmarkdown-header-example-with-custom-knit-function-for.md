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
* The `knit:` field replaces `rmarkdown::render` with a custom function specifying parameters for the rendering:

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

![](https://pbs.twimg.com/media/Bt8dgH-CQAEYNzy.png)
<blockquote class="twitter-tweet" lang="en-gb"><p>Utopian idea to reproduce entire paper from data <a href="https://twitter.com/swcarpentry">@swcarpentry</a> but AI/Inkscape fig&#39;s as well? 🎨 <a href="http://t.co/GCbcoBqF6z">http://t.co/GCbcoBqF6z</a> <a href="http://t.co/LUSWdhwbsP">pic.twitter.com/LUSWdhwbsP</a></p>&mdash; Louis (@biochemistries) <a href="https://twitter.com/biochemistries/status/495146925877112833">August 1, 2014</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>