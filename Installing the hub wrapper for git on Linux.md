The installation instructions for [github/hub](https://github.com/github/hub) don't consider developers not using Apple OSX / homebrew :astonished: You can install the Ruby gem and then sort of [install it through that](http://ruby-doc.org/gems/docs/h/hubflow-1.7.0/README_md.html#label-Standalone+via+RubyGems), but it gets awkward because of file permissions.

hub is [currently] a Ruby program, suitable for git > v1.7.3 (git version at time of writing = 1.9.1). The next iteration of hub - version 2.x, "in preview" - is [powered by Go](https://github.com/github/hub/issues/475).

After installation don't forget to add `eval "$(hub alias -s)"` to your startup script (`.bashrc`, `.bash_profile` *etc*) to have it alias over the git command.
> This simply outputs <code>alias git=hub</code>. I'm not sure why it's recommended, but I'd guess the idea is that if the program fails it won't succesfully assign the alias, so won't break your git

I also don't get why [others](http://eoinoc.net/install-hub-github-linux-mint/#comment-1572344901) are creating and using a private `bin` under the user's home directory: it doesn't seem to be suggested in the hub README any more, so I've replaced it with the standard `/usr/bin` directory in the script below.

### Standalone installation via `curl`

This link may change, ([as it has recently](http://eoinoc.net/install-hub-github-linux-mint/#comment-1572344901)), <strike>so I'd try Ruby `gem` installation</strike> but it's way simpler than the Ruby setup. This should work for the Go release in `hub` v2.x too.

`sudo curl https://hub.github.com/standalone -Lo /usr/bin/hub`<br />
`sudo chmod 755 /usr/bin/hub`

#### Ubuntu path problem

* Ubuntu users [need to edit `~/.profile`](http://eoinoc.net/install-hub-github-linux-mint/#comment-1042578844) to fix a path problem (see [eoinoc's guide](http://eoinoc.net/install-hub-github-linux-mint/) for details):

 ><code># set PATH so it includes user's private bin if it exists</code><br />
<code>if [ -d "$HOME/bin" ] ; then</code><br />
<code>PATH="$HOME/bin:$PATH"</code><br />
<code>fi</code>

### *Allez `hub`!*

`git clone <user>/<repo>` is really handy, see the [project guide](https://github.com/github/hub#readme) for a comprehensive list of `git`'s new "superpowers".

<br /><br /><br /><br /><br /><br /><br />

---

A bad idea:

#### Standalone installation via `gem`

If your Ruby `gems` version is > v1.3.2 (check with `gem -v`) you can <strike>[make life easy](http://www.rubydoc.info/gems/git-hub/1.3.0/frames#Standalone_via_RubyGems)</strike> take the scenic route to installation with

`gem install --user-install git-hub`

<blockquote>
<code>--user-install</code> only works if you have <code>~/.gem/ruby/{VERSION}/bin</code> in your PATH.<br /><br />

If you don't you'll be told so, so <a href="http://guides.rubygems.org/faqs/#user-install">add this to your shell startup script</a>:<br /><br />

<code>if which ruby >/dev/null && which gem >/dev/null; then</code><br />
<code>    PATH="$(ruby -rubygems -e 'puts Gem.user_dir')/bin:$PATH"</code><br />
<code>fi</code></code><br /><br />

(<a href="http://stackoverflow.com/questions/2119064/sudo-gem-install-or-gem-install-and-gem-locations">This</a> is why you shouldn't use <code>sudo gem install</code>. The alternative is <a href="http://stackoverflow.com/a/2119413/2668831">RVM</a>)
</blockquote>

`hub hub standalone > /usr/bin/hub && chmod 755 /usr/bin/hub`

> For `gems` < v1.3.2 [see here](https://www.jetbrains.com/ruby/webhelp/installing-and-uninstalling-gems.html)

You could then choose to `gem uninstall git-hub` (the gem-accessible one is [slowed down by Ruby runtime](https://gist.github.com/defunkt/284823) and during installation a message appears, advising "heavy users" to steer clear).