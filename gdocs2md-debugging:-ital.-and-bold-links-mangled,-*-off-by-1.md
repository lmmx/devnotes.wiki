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

i.e. **correct on first iteration**