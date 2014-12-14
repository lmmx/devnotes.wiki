The installation instructions for [`github/hub`](https://github.com/github/hub) don't consider the possibility that a developer might be using a Unix-like system not made by Apple :astonished: 

At present, `hub` is a Ruby program suitable for `git` > v1.7.3 (most recent `git` version at time of writing is 1.9.1), but `hub` 2.x currently in "preview" is [powered by Go](https://github.com/github/hub/issues/475).

## The easy route

If your Ruby `gems` version is > v1.3.2 (check with `gem -v`) you can [make life easy](http://www.rubydoc.info/gems/git-hub/1.3.0/frames#Standalone_via_RubyGems) with

`gem install git-hub`

`hub hub standalone > ~/bin/hub && chmod 755 ~/bin/hub`

> For `gems` < v1.3.2 [see here](https://www.jetbrains.com/ruby/webhelp/installing-and-uninstalling-gems.html)

You could then choose to `gem uninstall git-hub` (the gem-accessible one is [slowed down by Ruby runtime](https://gist.github.com/defunkt/284823)).

## The alternative route

This link may change, ([as it has recently](http://eoinoc.net/install-hub-github-linux-mint/#comment-1572344901)), so I'd use the above Ruby script. On the other hand, while it'll probably remain a functional gem, it'll need modifying for the Go release in `hub` 2.x (there'll probably be an equivalent).

<code>
curl https://hub.github.com/standalone -Lo ~/bin/hub
chmod 755 ~/bin/hub
</code>

## Ubuntu path problem

* Ubuntu users [need to edit `~/.profile`](http://eoinoc.net/install-hub-github-linux-mint/#comment-1042578844) to fix a path problem (see [eoinoc's guide](http://eoinoc.net/install-hub-github-linux-mint/) for details):
<code>
# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
PATH="$HOME/bin:$PATH"
fi
</code>