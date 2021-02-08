## Models

To quickly download TextZoom's required models:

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
wget "https://docs.google.com/uc?export=download&id=1IDvT51MXKSseDq3X57uPjOzeSYI09zip" -O "moran.pth"
mv moran.pth models/
```

Then change `TextZoom/src/config/super_resolution.yml` lines 39-41 to:

```yaml
    rec_pretrained: '../../../aster.pytorch/models/demo.pth.tar'
    moran_pretrained: '../../../MORAN_v2/models/moran.pth'
    crnn_pretrained: '../../../crnn.pytorch/models/crnn.pth'
```

Also change the number of GPUs if you don't have 4, line 14:

```yaml
  ngpu: 1
```

...and the model setup is done!

Additionally, in [this issue thread](https://github.com/JasonBoy1/TextZoom/issues/25)
the author _JasonBoy1_ says

> A buddy uploaded the best model weights after 42000 epochs of training on TextZoom data:
> https://drive.google.com/file/d/1j-g17V5kBmqS8giWNZuHe2d_GefAepCs/view?usp=sharing

So also make one for `TextZoom/download_model.sh`

```sh
wget "https://docs.google.com/uc?export=download&id=1j-g17V5kBmqS8giWNZuHe2d_GefAepCs" -O "textzoom.pth"
mkdir models
mv textzoom.pth models/
```

To get it to run on a single GPU, you need to change the section at line 157 of `interfaces/base.py`
([H/T yustiks](https://github.com/JasonBoy1/TextZoom/issues/28#issuecomment-769696216)) from:

```py
                if self.config.TRAIN.ngpu == 1:
                    model.load_state_dict(torch.load(self.resume)['state_dict_G'])
```

to:

```py
                if self.config.TRAIN.ngpu == 1:
                    state_dict = torch.load(self.resume)['state_dict_G']
                    from collections import OrderedDict
                    new_state_dict = OrderedDict()

                    for k, v in state_dict.items():
                        if 'module' not in k:
                            k = 'module.'+k
                        else:
                            k = k.replace('features.module.', 'module.features.')
                        new_state_dict[k]=v

                    model.load_state_dict(new_state_dict)
                    # model.load_state_dict(torch.load(self.resume)['state_dict_G'])
```

## Requirements

From a quick look with `grep`, the requirements are:

```
torch
torchvision
IPython
numpy
pillow
PyYAML
easydict
editdistance
scipy
tqdm
cv2
opencv-python
lmdb
six
thop
matplotlib
```

- Note that this means pytorch comes conda but thop comes from pip...

```sh
conda create -n textzoom
conda activate textzoom
conda install cudatoolkit=11.0.3 -c conda-forge
conda install pytorch=1.7.1 torchvision=0.8.2 -c pytorch # also gets python=3.8.5
pip install $(cat requirements.txt | grep -Ev "^(torch(vision)?)$")
```

Lastly, ensure the environment variable `CUDA_VISIBLE_DEVICES` is set, else
add to your `.bashrc`:

```sh
export CUDA_VISIBLE_DEVICES="0"
```

## Demo

Run the pre-trained model by creating the directory `images/` in the repo's top directory (alongside
`src`, not inside it) then `cd src/`:

```sh
python3 main.py --demo --demo_dir='./images/' --resume='models/textzoom.pth' --STN --mask
```
