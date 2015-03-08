I'm trying to figure out the cause within the code here, but italicised links are output as mangled markdown. For *e.g.* :

![](http://i.imgur.com/k8Aj6Jw.png)

[`gdocs2md`](https://github.com/mangini/gdocs2md) markdown output:

<blockquote>###### Notes on Tamara Munzer’s 2000 dissertation, [Interactive visualization of large graphs and networks](https://graphics.stanford.edu/papers/munzner_thesis/index.html) (*[pd*f](https://graphics.stanford.edu/papers/munzner_thesis/all.onscreen.pdf))

"*When I was considering graduate schools a few years later, a major part of my decision-making procedure was to read through the previous decade of **[Siggraph proceeding*s](http://www.siggraph.org/learn/open-access-s2014-conference-proceedings)*. I ended up at Stanford because I found that the papers that most delighted me had Pat’s name on them. What I value most about this past five years was the opportunity to absorb not only his insights into the specifics of my work, but his fundamental approach to research that emphasizes rigor and first principles*"</blockquote>

which when rendered gives:

> ###### Notes on Tamara Munzer’s 2000 dissertation, [Interactive visualization of large graphs and networks](https://graphics.stanford.edu/papers/munzner_thesis/index.html) (*[pd*f](https://graphics.stanford.edu/papers/munzner_thesis/all.onscreen.pdf))

> "*When I was considering graduate schools a few years later, a major part of my decision-making procedure was to read through the previous decade of **[Siggraph proceeding*s](http://www.siggraph.org/learn/open-access-s2014-conference-proceedings)*. I ended up at Stanford because I found that the papers that most delighted me had Pat’s name on them. What I value most about this past five years was the opportunity to absorb not only his insights into the specifics of my work, but his fundamental approach to research that emphasizes rigor and first principles*"

![](http://i.imgur.com/zWJbPgE.png)

    pOut=pOut.substring(0, off)+'*'+pOut.substring(off, lastOff)+'*'+pOut.substring(lastOff);

pOut = `"Notes on Tamara Munzer’s 2000 dissertation, Interactive visualization of large graphs and networks ([pdf](https://graphics.stanford.edu/papers/munzner_thesis/all.onscreen.pdf))"`

i.e. mappings (`attrs` array) are correct on first iteration, then after URL is processed two additional characters lead to off-by-one error. This is classic text-algo problem, potential for italic/bold within string means only OK if you either

* apply URL `[]()` modification first, then update `attrs` array accordingly on relevant values
   * benefit: always just start character +1 (∵ `[X`), end character +1 (∵ `[...X`)
* apply bold/italic modification first, then update `attrs` array accordingly
   * disadvantage: multiple parts of the if statement would need to be edited for different cases:
     * if *italic* start character ++1 (∵ `*X`), end character ++1 (∵ `*...X`)
     * if **bold** start character ++2 (∵ `**X`), end character ++2 (∵ `**...X`)
     * if ***bold italic*** start char ++3 (∵ `***X`), end char ++3 (∵ `***...X`)

Common sense points to the former - make a single URL modification, and inform the styling sections of the change to the mapping of the original string.

Equivalent in previously deployed R script: [abbreviation substitution algorithm, modifying variable for string length at each iteration](https://github.com/lmmx/scholaRdaemon/blob/d29e2f0d205da3a1602572557adef044603cf0fb/R/scholaRdaemon.R#L281).