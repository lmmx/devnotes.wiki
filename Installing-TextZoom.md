To quickly download TextZoom and its dependencies:

```sh
git clone git@github.com:JasonBoy1/TextZoom.git
git clone git@github.com:meijieru/crnn.pytorch.git
git clone git@github.com:Canjie-Luo/MORAN_v2.git
git clone git@github.com:ayumiymk/aster.pytorch.git
```

Create and run `aster.pytorch/download_model.sh`:

```sh
wget https://github.com/ayumiymk/aster.pytorch/releases/download/v1.0/demo.pth.tar
mkdir models
mv demo.pth.tar models/
```

Create and run `crnn.pytorch/download_model.sh`:

```sh
wget --content-disposition "https://www.dropbox.com/s/dboqjk20qjkpta3/crnn.pth?dl=1"
mv "crnn.pth" models/
```

Create and run `MORAN_v2/download_model.sh`:

```sh
wget "https://docs.google.com/uc?export=download&id=1IDvT51MXKSseDq3X57uPjOzeSYI09zip" -O
"moran.pth"
mv moran.pth models/
```

Then change `TextZoom/src/config/super_resolution.yml` lines 39-41 to:

```yaml
    rec_pretrained: '../../../aster.pytorch/models/demo.pth.tar'
    moran_pretrained: '../../../MORAN_v2/models/moran.pth'
    crnn_pretrained: '../../../crnn.pytorch/models/crnn.pth'
```

...and the setup is done!
