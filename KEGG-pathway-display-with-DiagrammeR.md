```r
# install.packages('DiagrammeR')
# requires V8 package (in turn requires `apt-get install libv8-dev`)

# source("http://bioconductor.org/bioclite.r")
# biocLite("KEGGgraph")
# biocLite('Rgraphviz')

# library('DiagrammeR')
# library('KEGGgraph')
# library('Rgraphviz')
```

Download your KGML (`.xml`) for the organism/pathway from KEGG, e.g. adenine pathway in *S. cerevisiae*:

![](https://github.com/lmmx/devnotes/blob/master/images/KEGG%20PATHWAY:%20Purine%20metabolism%20-%20Saccharomyces%20cerevisiae%20(budding%20yeast)%20-%20Google%20Chrome_011.png?raw=true)

KEGGgraph parses KEGG XML ("KGML") into graph models in R

```r
# purine.kgml <- system.file("sce00230.xml", package="KEGGgraph")
# ^ did not work

purine.kgml <- "sce00230.xml"
purine.graph <- parseKGML2DataFrame(purine.kgml, genesOnly = FALSE)
# purine.graph is Formal class graphNEL
```

`DiagrammeR` works with [DOT language](https://en.wikipedia.org/wiki/DOT_(graph_description_language)) graph specifications. `graphViz` can create these from this data frame (actually I think it's a `Diagrammer` function) :

```r

```