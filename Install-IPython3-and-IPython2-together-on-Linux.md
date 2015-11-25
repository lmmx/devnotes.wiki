Installing IPython 3 on Linux while retaining IPython 2 is possible (as described [here](http://people.duke.edu/~ccc14/sta-663/Jupyter.html#installing-python3-while-keeping-python2)):

* First install `conda` (miniconda is the bare build necessities rather than 100+ other FOSS packages, installer available as a simple shell script [here](http://conda.pydata.org/docs/install/quick.html))
* `bash Miniconda*-latest-Linux-x86_64.sh`

   Warning received:

   ```
WARNING:
    You currently have a PYTHONPATH environment variable set. This may cause
    unexpected behavior when running the Python interpreter in Miniconda3.
    For best results, please verify that your PYTHONPATH only points to
    directories of packages that are compatible with the Python interpreter
    in Miniconda3: /home/louis/Downloads/yes
```

* once installed you can use a Conda python3 session to pip install IPython 3, specifying the current version of python (I think this is optional - I changed it from 3.4 on the [Duke guide](http://people.duke.edu/~ccc14/sta-663/Jupyter.html))

   ```sh
conda create -n python3 python=3.5 anaconda
```

   ...this will install 100+ packages? Takes ages - numpy, libxslt, lxml etc - but includes `pip`, required for next step. [Click here](https://gist.github.com/lmmx/74750b140ec320d42345) to see example output.

   ```
source activate python3
pip install -U ipython
ipython3 kernelspec install-self
```

> ### Now, restart your notebook server
> If you were successful, you should now see a large number of kernnel options in the New drop dwon menu.

> Note that you can also change the kernel used for each individual cell!