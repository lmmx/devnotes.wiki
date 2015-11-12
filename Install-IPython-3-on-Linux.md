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
source activate python3
```

   ...this will install 100+ packages? Takes ages - numpy, libxslt, lxml etc - but includes `pip`, required for next step:

   ```
pip install -U ipython
ipython3 kernelspec install-self
```

> ### Now, restart your notebook server
> If you were successful, you should now see a large number of kernnel options in the New drop dwon menu.

> Note that you can also change the kernel used for each individual cell!

```
...
bokeh-0.10.0-p 100% |################################| Time: 0:00:01   2.79 MB/s
jupyter_client 100% |################################| Time: 0:00:00 172.41 kB/s
matplotlib-1.4 100% |################################| Time: 0:00:34   1.37 MB/s
nbformat-4.0.1 100% |################################| Time: 0:00:00 248.97 kB/s
odo-0.3.4-py35 100% |################################| Time: 0:00:00 406.63 kB/s
pyopenssl-0.15 100% |################################| Time: 0:00:00   1.21 MB/s
statsmodels-0. 100% |################################| Time: 0:00:01   3.45 MB/s
blaze-core-0.8 100% |################################| Time: 0:00:01 477.57 kB/s
ipykernel-4.1. 100% |################################| Time: 0:00:00 423.73 kB/s
nbconvert-4.0. 100% |################################| Time: 0:00:00 476.35 kB/s
scikit-image-0 100% |################################| Time: 0:00:07   3.46 MB/s
jupyter_consol 100% |################################| Time: 0:00:00 177.31 kB/s
notebook-4.0.6 100% |################################| Time: 0:00:11 398.83 kB/s
qtconsole-4.1. 100% |################################| Time: 0:00:01 106.60 kB/s
ipython-notebo 100% |################################| Time: 0:00:00   3.06 MB/s
ipython-qtcons 100% |################################| Time: 0:00:00 584.49 kB/s
ipywidgets-4.1 100% |################################| Time: 0:00:00 255.95 kB/s
spyder-2.3.7-p 100% |################################| Time: 0:00:06 345.50 kB/s
jupyter-1.0.0- 100% |################################| Time: 0:00:00 925.32 kB/s
spyder-app-2.3 100% |################################| Time: 0:00:00   4.38 MB/s
anaconda-2.4.0 100% |################################| Time: 0:00:00   1.95 MB/s
Extracting packages ...
[      COMPLETE      ]|#################################################################################################################################################################| 100%
Linking packages ...
[      COMPLETE      ]|#################################################################################################################################################################| 100%
#
# To activate this environment, use:
# $ source activate python3
#
# To deactivate this environment, use:
# $ source deactivate
#
```