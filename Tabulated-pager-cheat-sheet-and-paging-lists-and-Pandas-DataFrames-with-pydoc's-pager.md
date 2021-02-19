* `column -t` automatically sets column width in TSV
* there's also a way to specify width (not column?) which I can't remember...
* `less -S` sets the pager to not wrap, entering a number (e.g. 4) then the right arrow moves rightwards 4 characters off-screen at a time

## pydoc pager

If you export `PAGER` as `less -S` in your `.bashrc`:

```sh
# for Python with pydoc.pager in ~/.pythonrc :: listpager()
export PAGER='less -S'
```

Then you can set up the following Python functions (I put them in my `~/.pythonrc` which loads in every Python session\*)

```sh
from pydoc import pager
from pandas import option_context

def listpager(a_list):
    pager("\n".join([i if type(i) is str else repr(i) for i in a_list]))

def dfpager(dataframe):
    with option_context('display.max_rows', None, 'display.max_columns', None):
        listpager([dataframe.to_string()])
```

`listpager` lets you page a list (or any long string) using the system pager, and the `dfpager` function does the same for pandas DataFrames. I use these all the time now!

\* Note that this means you must have `pandas` in every environment... but if you use it a lot that might be OK!

**Update** after getting annoyed by the `ModuleNotFoundError` when loading in an environment without
pandas (often installing pandas just to make it go away!) I modified `.pythonrc` to the following:

```py
from pydoc import pager as _pager
from pprint import pformat, pprint

def listpager(l):
    _pager("\n".join([i if type(i) is str else repr(i) for i in l]))

try:
    from pandas import option_context
    no_pandas = False
except ModuleNotFoundError as e:
    no_pandas = True # No pandas in environment, skip

def dfpager(df):
    if no_pandas:
        return
    with option_context("display.max_rows", None, "display.max_columns", None):
        listpager([df.to_string()])

def prettypager(anything_pprintable):
    listpager(pformat(anything_pprintable).split("\n"))

# Clean up the namespace
if no_pandas:
    del dfpager
del no_pandas
```
