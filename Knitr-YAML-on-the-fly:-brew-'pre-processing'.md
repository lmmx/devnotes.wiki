As described in issue [455](https://github.com/yihui/knitr/issues/455) of the knitr package, a `preprocessor` hook was misguided, rather it's suggested to write YAML headers programmatically via the `brew` package and temporary intermediate .Rmd files.

Inline R can be given in headers only where unevaluated text is appropriate: [for example](http://stackoverflow.com/questions/23449319/yaml-current-date-in-rmarkdown) the `date:` and `title:` fields.

Ramnath provides an example of such YAML headers in [this SO answer](http://stackoverflow.com/a/23458768/2668831)