Git LFS is usually just `git lfs install` but this fails on Ubuntu 20.04,
instead I had to install via APT:

```sh
apt install git-lfs
```

It's documented [here](https://github.com/git-lfs/git-lfs/pull/4080)

You can then use sources like HuggingFace
