```r
install.packages('DiagrammeR')
# requires V8 package (in turn requires `apt-get install libv8-dev`)

source("http://bioconductor.org/bioclite.r")
biocLite("KEGGgraph")

library('DiagrammeR')
library('KEGGgraph')
```

Download your KGML (`.xml`) for the organism/pathway from KEGG, e.g. adenine pathway in *S. cerevisiae*:

![](https://github.com/lmmx/devnotes/blob/master/images/KEGG%20PATHWAY:%20Purine%20metabolism%20-%20Saccharomyces%20cerevisiae%20(budding%20yeast)%20-%20Google%20Chrome_011.png?raw=true)

KEGGgraph parses KEGG XML ("KGML") into graph models in R