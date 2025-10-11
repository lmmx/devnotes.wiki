As the [docs](https://mergiraf.org/usage.html#registration-as-a-git-merge-driver) say, it’s best to install mergiraf as a merge driver

First grab the binary

```sh
cargo binstall mergiraf
```

Then configure git:

```sh
git config --global merge.mergiraf.name mergiraf
git config --global merge.mergiraf.driver 'mergiraf merge --git %O %A %B -s %S -x %X -y %Y -p %P -l %L'
```

Then make/edit your git config

```sh
mkdir -p ~/.config/git
echo '* merge=mergiraf' >> ~/.config/git/attributes
```

Lastly enable diff3 conflict style

```sh
git config --global merge.conflictStyle diff3
```