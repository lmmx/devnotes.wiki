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