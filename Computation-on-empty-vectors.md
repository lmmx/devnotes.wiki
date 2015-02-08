> *Backup of [wiki.r-project.org/rwiki/doku.php?id=tips:surprises:emptysetfuncs](http://wiki.r-project.org/rwiki/doku.php?id=tips:surprises:emptysetfuncs), which various pages online such as [this archived mailgroup conversation](https://stat.ethz.ch/pipermail/r-help/2008-November/180839.html) refer to yet is no longer available. [A single archiving](https://web.archive.org/web/20070811070325/http://wiki.r-project.org/rwiki/doku.php?id=tips:surprises:emptysetfuncs) on the Wayback Machine has saved it for posterity yet the site is not indexed by Google. Below is the page as recorded in August 2007.*

<h1>Computation on empty vectors</h1>
<div class="level1">

<p>
 — <em><a href="mailto:tplate@acm.org" class="mail JSnocheck" title="tplate@acm.org">Tony Plate</a> 2006/01/09 [last tested: 2006/02/01 on R 2.2.1]</em> <img src="/web/20070811070325im_/http://wiki.r-project.org/rwiki/lib/images/smileys/u.gif" class="middle" alt=":U:"> 
</p>

<p>
It surprises some people that the sum of the empty set is zero and the product of the empty set is one, i.e.: 
</p>
<pre class="code r"><span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum"><span class="kw3">sum</span></a><span class="br0">(</span><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric"><span class="kw4">numeric</span></a><span class="br0">(</span><span class="nu0">0</span><span class="br0">)</span><span class="br0">)</span>
<span class="co2"> [1] 0</span>
<span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod"><span class="kw4">prod</span></a><span class="br0">(</span><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric"><span class="kw4">numeric</span></a><span class="br0">(</span><span class="nu0">0</span><span class="br0">)</span><span class="br0">)</span>
<span class="co2"> [1] 1</span></pre>
<p>
 (<code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric" title="numeric(length = 0)" class="rfunction">numeric</a>(0)</code> creates a numeric vector of zero length).
</p>

<p>
There are good reasons for this, and it always will be like this.  Here are some of the reasons: 
</p>
<ul>
<li class="level1"><div class="li"> The way to think about it is: <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=rep" title="rep(x, times, ...)" class="rfunction">rep</a>(x, n)) == x^n</code>, which works for <code>n = 0</code> too (via Gabor Grothendieck)</div>
</li>
</ul>
<ul>
<li class="level1"><div class="li"> Or more generally, as Thomas Lumley points out: The output of sum and prod is always of length 1, so <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum" title="sum(..., na.rm = FALSE)" class="rfunction">sum</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric" title="numeric(length = 0)" class="rfunction">numeric</a>(0))</code> and <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric" title="numeric(length = 0)" class="rfunction">numeric</a>(0))</code> should be of length 1 (or give an error).  It is convenient that <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum" title="sum(..., na.rm = FALSE)" class="rfunction">sum</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=c" title="c()" class="rfunction">c</a>(x, y))</code> is equal to <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum" title="sum(..., na.rm = FALSE)" class="rfunction">sum</a>(x) + <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum" title="sum(..., na.rm = FALSE)" class="rfunction">sum</a>(y)</code> and that <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=c" title="c()" class="rfunction">c</a>(x, y))</code> is equal to <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(x) * <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(y)</code>, which motivates making <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum" title="sum(..., na.rm = FALSE)" class="rfunction">sum</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric" title="numeric(length = 0)" class="rfunction">numeric</a>(0))</code> give 0 and <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric" title="numeric(length = 0)" class="rfunction">numeric</a>(0))</code> give 1.</div>
</li>
</ul>
<ul>
<li class="level1"><div class="li"> Code that inadvertently (or perhaps intentionally) sums empty sets gives sensible results, e.g., (from Duncan Murdoch):</div>
</li>
</ul>
<pre class="code r"><span class="re3"> &gt;</span> <span class="re5">x</span> &lt;- <span class="nu0">1</span>:<span class="nu0">10</span>
<span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum"><span class="kw3">sum</span></a><span class="br0">(</span><span class="re5">x</span><span class="br0">)</span>
<span class="co2"> [1] 55</span>
<span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum"><span class="kw3">sum</span></a><span class="br0">(</span><span class="re5">x</span><span class="br0">[</span><span class="re5">x</span>&gt;<span class="nu0">5</span><span class="br0">]</span><span class="br0">)</span>
<span class="co2"> [1] 40</span>
<span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum"><span class="kw3">sum</span></a><span class="br0">(</span><span class="re5">x</span><span class="br0">[</span><span class="re5">x</span>&gt;<span class="nu0">10</span><span class="br0">]</span><span class="br0">)</span>
<span class="co2"> [1] 0</span></pre><ul>
<li class="level1"><div class="li"> ... and since (regular) <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=log" title="log(x, base = exp(1))" class="rfunction">log</a>(prod) == <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum" title="sum(..., na.rm = FALSE)" class="rfunction">sum</a>(log) <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=prod" title="prod(..., na.rm = FALSE)" class="rfunction">prod</a>(<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=numeric" title="numeric(length = 0)" class="rfunction">numeric</a>(0))</code> should be 1 if we want to preserve this marvelous property – Latchezar Dimitrov</div>
</li>
<li class="level1"><div class="li"> The general principle is that a function made by ‘reducing’ a vector with an associative binary operator, when applied to an empty vector, gives the identity element for the operator. E.g., the identity element for <code>+</code> is zero, for <code>*</code> is one, for AND is TRUE. (from Thomas Lumely on R-help).</div>
</li>
<li class="level1"><div class="li"> Here’s an excerpt from what Wikipedia says about Operations on the empty set:</div>
</li>
</ul>

<p>
</p><div class="noteclassic"><p> Operations performed on the empty set (as a set of things to be operated upon) can also be confusing. (Such operations are nullary operations.) For example, the sum of the elements of the empty set is zero, but the product of the elements of the empty set is one (see empty product). This may seem odd, since there are no elements of the empty set, so how could it matter whether they are added or multiplied (since “they” do not exist)? Ultimately, the results of these operations say more about the operation in question than about the empty set. For instance, notice that zero is the identity element for addition, and one is the identity element for multiplication. (<a href="/web/20070811070325/http://en.wikipedia.org/wiki/Empty_set" class="urlextern" title="http://en.wikipedia.org/wiki/Empty_set" rel="nofollow">http://en.wikipedia.org/wiki/Empty_set</a>) </p></div><p> 
</p>
<ul>
<li class="level1"><div class="li"> An additional example of surprising behavior when dealing with logical comparisons of empty sets (from Marc Schwartz):</div>
</li>
</ul>
<pre class="code r"><span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=all"><span class="kw3">all</span></a><span class="br0">(</span><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=c"><span class="kw3">c</span></a><span class="br0">(</span><span class="re1">NA</span>, <span class="re1">NA</span>, <span class="re1">NA</span><span class="br0">)</span> &gt; <span class="re1">NA</span>, <span class="re4"><span class="re5">na</span></span><span class="re5">.rm</span> = <span class="re1">TRUE</span><span class="br0">)</span>
<span class="br0">[</span><span class="nu0">1</span><span class="br0">]</span> <span class="re1">TRUE</span></pre>
<p>
 By evaluating the logical comparisons within the parens and then applying <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=all" title="all(..., na.rm = FALSE)" class="rfunction">all</a>() to the result, we get: 
</p>
<pre class="code r"><span class="re3"> &gt;</span> <span class="re5">x</span> &lt;- <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=c"><span class="kw3">c</span></a><span class="br0">(</span><span class="re1">NA</span>, <span class="re1">NA</span>, <span class="re1">NA</span><span class="br0">)</span> &gt; <span class="re1">NA</span>
<span class="re3"> &gt;</span> <span class="re5">x</span>
<span class="br0">[</span><span class="nu0">1</span><span class="br0">]</span> <span class="re1">NA</span> <span class="re1">NA</span> <span class="re1">NA</span>
<span class="re3"> &gt;</span> <span class="re5">x</span> &lt;- <span class="re5">x</span><span class="br0">[</span>!<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=is.na"><span class="kw3">is.na</span></a><span class="br0">(</span><span class="re5">x</span><span class="br0">)</span><span class="br0">]</span>       <span class="co3"># remove NA's from the result</span>
<span class="re3"> &gt;</span> x
<a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=logical"><span class="kw4">logical</span></a><span class="br0">(</span><span class="nu0">0</span><span class="br0">)</span>
<span class="re3"> &gt;</span> <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=all"><span class="kw3">all</span></a><span class="br0">(</span><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=logical"><span class="kw4">logical</span></a><span class="br0">(</span><span class="nu0">0</span><span class="br0">)</span><span class="br0">)</span>
<span class="br0">[</span><span class="nu0">1</span><span class="br0">]</span> <span class="re1">TRUE</span></pre>
<p>
 <code><a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=logical" title="logical(length = 0)" class="rfunction">logical</a>(0)</code> is an empty set, thus is TRUE.
</p>

<p>
To expand on the comments from the Wikipedia page on Empty Sets referenced above:
</p>

<p>
</p><div class="noteclassic"><p> The empty set is not the same thing as nothing; it is a set with nothing inside it, and a set is something. This often causes difficulty among those who first encounter it. It may be helpful to think of a set as a bag containing its elements; an empty bag may be empty, but the bag itself certainly exists.
</p>

<p>
By the definition of subset, the empty set is a subset of any set A, as every element x of {} belongs to A. If it is not true that every element of {} is in A, there must be at least one element of {} that is not present in A. Since there are no elements of {} at all, there is no element of {} that is not in A, leading us to conclude that every element of {} is in A and that {} is a subset of A. Any statement that begins “for every element of {}” is not making any substantive claim; it is a vacuous truth. <strong>This is often paraphrased as “everything is true of the elements of the empty set.</strong>” </p></div><p> Another example of interest: 
</p>
<pre class="code r"><span class="re5">R</span>&gt; <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum"><span class="kw3">sum</span></a><span class="br0">(</span><span class="re1">NA</span><span class="br0">)</span>
<span class="br0">[</span><span class="nu0">1</span><span class="br0">]</span> <span class="re1">NA</span>
<span class="re5">R</span>&gt; <a href="/web/20070811070325/http://wiki.r-project.org/rwiki/rhelp.php?id=sum"><span class="kw3">sum</span></a><span class="br0">(</span><span class="re1">NA</span>, <span class="re4"><span class="re5">na</span></span><span class="re5">.rm</span>=<span class="re1">TRUE</span><span class="br0">)</span>
<span class="br0">[</span><span class="nu0">1</span><span class="br0">]</span> <span class="nu0">0</span></pre>
<p>
 The latter summation is the sum of an empty set and is (by the above rules) 0.
</p>

</div>