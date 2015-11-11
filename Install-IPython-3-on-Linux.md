Installing IPython 3 on Linux while retaining IPython 2 is possible (as described [here](http://people.duke.edu/~ccc14/sta-663/Jupyter.html#installing-python3-while-keeping-python2)):

* First install `conda` (miniconda is the bare build necessities rather than 100+ other FOSS packages, installer available as a simple shell script [here](http://conda.pydata.org/docs/install/quick.html))

* once installed you can use a Conda python3 session to pip install IPython 3, 

   ```sh
conda create -n python3 python=3.4 anaconda
source activate python3
pip install -U ipython
ipython3 kernelspec install-self
```

> ### Now, restart your notebook server
> If you were successful, you should now see a large number of kernnel options in the New drop dwon menu.

> Note that you can also change the kernel used for each individual cell!