The "[Digital Object Identifier](https://en.wikipedia.org/wiki/Digital_object_identifier)” uniquely identifies a research paper (and recently it's being co-opted to reference associated datasets). There're  [interesting and troublesome exceptions](http://biochemistri.es/post/69580411732/on-going-deeper-than-the-article), but in the vast majority of cases any paper published in at least the last 10 years or so will have one.

Although NCBI Pubmed does a great job of cataloguing biomedical literature, another site, [doi.org](http://doi.org) provides a consistent gateway to the original source of the paper. You only need to prepend the DOI to "dx.doi.org/" to generate a working redirection link. 

<iframe width="560" height="315" src="//www.youtube.com/embed/iCFVVexp30o?rel=0" frameborder="0" allowfullscreen></iframe>

Last week the NCBI [posted a webinar](https://www.youtube.com/watch?v=iCFVVexp30o) detailing the inner workings of *Entrez Direct*, the command line interface for [Unix](https://en.wikipedia.org/wiki/Unix) computers (GNU/Linux, and Macs; Windows users can fake it with [Cygwin](https://en.wikipedia.org/wiki/Cygwin)). It revolves around a custom XML parser written in [Perl](https://en.wikipedia.org/wiki/Perl) (typical for bioinformaticians) encoding subtle 'switches' to tailor the output just as you would from the web service (albeit with a bit more of the inner workings on show).

I've pieced together a bit of a home pipeline, which has a function to generate citations from files listing basic bibliographic information, and in the final piece of the puzzle now have a custom function (or several) that does its best to find a single unique article matching the author, publication year, and title of a paper systematically.

*Entrez Direct* has concise [documentation](http://www.ncbi.nlm.nih.gov/books/NBK179288/), and this setup  can also be used to access genetic, oncology ([OMIM](https://en.wikipedia.org/wiki/Online_Mendelian_Inheritance_in_Man)), protein, and other types of data.

When installing the setup script added a "`source .bashrc`" command to my .bashrc, 'sourcing' my .bash_profile, which was already in turn 'sourcing' my .bashrc, effectively putting every new terminal command prompt in an infinite loop - watch out for this if your terminals freeze then quit after installation!

The scripts below are [available here](https://gist.github.com/lmmx/3c9406c4ec2c42b82158/edit), I'll update them on the GitHub Gist if I make amendments:

<script src="https://gist.github.com/lmmx/3c9406c4ec2c42b82158.js"></script>

The main functions in the script are `AddPubDOI` and `AddPubTableDOIs`, the former being executed for every line in the input (reading from a table). Weird bug/programming language feature who knows where - you can't use the [traditional `while read variable;` `do function(variable);` `done < inputfile` construction](http://stackoverflow.com/questions/10929453/bash-scripting-read-file-line-by-line) to handle a file line by line, so I resorted to [`cat`](https://en.wikipedia.org/wiki/Cat_(Unix)) trickery. I blame Perl.

* `cutf` is my shorthand to tell the [`cut`](https://www.gnu.org/software/gawk/manual/html_node/Cut-Program.html) command I want a specific column in a tab-separated file or variable.
* `striptoalpha` is a function I made here to turn paper titles into all-lowercase squished together strings of letters (no dashes, commas etc that might get in the way of text comparison) in a really crude way of checking one name against another. This part of the script could easily be improved, but I was just sorting out one funny case - usually matching author and year and using a loose title match will be sufficient to find the matching Pubmed entry, for which a DOI can be found.
* `pubmed` chains together: `esearch` to search pubmed for the query; `efetch` to get the document (i.e. article) summaries as XML; and `xtract` to get the basic info. I don't use this in my little pipeline setup, rather I kept my options open and chose to get more information, and match within blocks of the XML for the DOI. It's not so complicated to follow, as well as my code there's [this example on Biostars](https://www.biostars.org/p/98483/).
* `pubmeddocsum` just does the first 2 of the steps above: providing full unparsed XML 'docsums'
* `pubmedextractdoi` gets date and DOI information as columns, then uses GNU awk to rearrange the columns in the output
* `pubmeddoi` gives just the DOI column from said rearranged output
* `pubmeddoimulti` has 'multiple' ways to try and get the DOI for an article matched from searching Pubmed: firstly from the DOI output, then attempting to use the [pmid2doi](http://pmid2doi.org/) service output.
* `pmid2doimulti` does as for `pubmeddoimulti` but from a provided PMID
* `pmid2doi` handles the *pmid2doi.org* response, `pmid2doincbi` the *Entrez Direct* side, both feed into `pmid2doimulti`.

Rookie's disclaimer: I'm aware pipelines are suposed to contain more um, pipes, but I can't quite figure out an easy way to make these functions 'pipe' to one another, so I'm sticking with passing the output to the next as input (`"$@"` in [*bash*](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) script).