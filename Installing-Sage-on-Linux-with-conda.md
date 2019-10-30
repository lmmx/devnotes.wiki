- I've had to reinstall Python and got around to reinstalling Sage after taking a while to figure it out the first time
- Note that I didn't find `mamba` useful in solving the environment faster, and don't think it's possible/advisable to install into your main environment at this time (instead put it in its own environment)

Install as follows:
- Check that `conda-forge` is in your `conda env` channels with `conda
  - Either `view ~/.condarc` or `conda config --show-sources`
- `conda search sage -c conda-forge`
  - `version` - check the current version [here](http://doc.sagemath.org/html/en/)
  - `build` - find the build corresponding to your version of Python by running `conda info | grep python`
- At the time of writing this means version `8.9` and build `py37_0`
- This gives the command: `conda create -n sage sage=8.9=py37_0 python=3.7 -c conda-forge`
  - If you don't specify the Python version you'll have to wait for it to figure out whether all the other versions are "compatible"
- Run `conda activate sage` to be able to use the `sage` command