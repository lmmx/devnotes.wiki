You can mix variables into the markdown cells of Jupyter notebooks

I had 2 locations for `jupyter_nbconvert_config.py` :

* `~/anaconda3/lib/python3.5/site-packages/nbconvert/tests/files/jupyter_nbconvert_config.py`
* `~/anaconda3/pkgs/nbconvert-4.0.0-py35_0/lib/python3.5/site-packages/nbconvert/tests/files/jupyter_nbconvert_config.py`

I chose the former, although **this is very clearly going to break when I next update Python**. :sweat: 

I added:

```python
#python markdown extension
#see https://github.com/ipython-contrib/IPython-notebook-extensions/wiki/python-markdown
c.Exporter.preprocessors = [ 'pymdpreprocessor.PyMarkdownPreprocessor' ]
```

to the end of the file

Note this warning:

> Caution: There is no restriction in the expression you can embed in `{{ }}`. Be careful as you might crash your browser if you return too large datasets.

I then downloaded zip [defaulting to master branch, for IPython 4.x] of [the `ipython-contrib/IPython-notebook-extensions` repo](https://github.com/ipython-contrib/IPython-notebook-extensions) and extracted to `~/.ipython/nbextensions/IPython-notebook-extensions`

...ended in

```
Package: nbextensions-master-py35_0
source tree in: /home/louis/anaconda3/conda-bld/work
+ python setup.py install
Traceback (most recent call last):
  File "setup.py", line 10, in <module>
    import IPython
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/__init__.py", line 47, in <module>
    from .core.application import Application
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/core/application.py", line 24, in <module>
    from IPython.core import release, crashhandler
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/core/crashhandler.py", line 28, in <module>
    from IPython.core import ultratb
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/core/ultratb.py", line 116, in <module>
    from IPython.utils import path as util_path
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/utils/path.py", line 19, in <module>
    from IPython.utils.process import system
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/utils/process.py", line 19, in <module>
    from ._process_posix import system, getoutput, arg_split, check_pid
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/IPython/utils/_process_posix.py", line 24, in <module>
    import pexpect
  File "/home/louis/anaconda3/envs/_build/lib/python3.5/site-packages/pexpect/__init__.py", line 69, in <module>
    from .exceptions import ExceptionPexpect, EOF, TIMEOUT
ImportError: No module named 'pexpect.exceptions'
Command failed: /bin/bash -x -e /home/louis/anaconda3/conda-bld/work/conda_build.sh
```

(`pexpect` is installed with pip3 in anaconda3 environment)

:disappointed: 

## Alternative approach to Conda

`./setup.py install`

```
./setup.py: line 2: $'\r': command not found
from: can't read /var/mail/jupyter_core.paths
from: can't read /var/mail/traitlets.config.loader
```

...maybe not then