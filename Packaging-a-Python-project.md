## Initial setup for package metadata

- [ ] `git init`

- [ ] `.gitignore`
  <details><summary><em>Examples:</em></summary>
  <p>

  - [pyx-sys](https://github.com/lmmx/pyx-sys/blob/master/.gitignore) and [mvdef](https://github.com/lmmx/mvdef/blob/master/.gitignore)
    - packaged projects with vim swap files and Python build/dist artifacts (`build`, `dist`, `.eggs` etc.)
  - [dx](https://github.com/lmmx/dx/blob/master/.gitignore)
    - a packaged project as above, also with `store/` and `tmp/` data directories
  - [emoji-liif](https://github.com/lmmx/emoji-liif/blob/master/.gitignore) with Jupyter notebooks

  </p>
</details>

- [ ] `README.md`
  <details><summary><em>More details:</em></summary>
  <p>

  - title e.g. `# myproject` (add a brief description, copy this to the GitHub repo description)
  - `## Usage` (brief note on what usage will look like if you've not written it yet)
  - `## Requirements` list `- Python 3` and if there are many packages, put them on one line usually
    - These should be the proper human-readable names (the pip names may differ, they go in requirements.txt)
    - If there are complex conda environment requirements or different options, write a little backticked block
      to reproduce it ([as here for `emoji-liif`](https://github.com/lmmx/emoji-liif/blob/master/README.md#requirements))

  </p>
- [ ] `LICENSE`
  <details><summary><em>Details/example:</em></summary>
  <p>

  - If you haven't pushed to GitHub yet, copy a LICENSE (the text will be detected)
    - E.g. from [dx](https://github.com/lmmx/dx/blob/master/LICENSE) (click 'Raw' to get plain text)
  
  - GitHub has a LICENSE picker tool at `https://github.com/USER/REPO/community/license/new?branch=master`
    - E.g. add `&template=agpl-3.0` for a GPL license, or `&template=mit` for MIT license

  </p>
- [ ] `pyproject.toml`
  <details><summary><em>More details:</em></summary>
  <p>

  - Handles the requirements for building binaries/wheels to ship (not required for package users),
    namely `setuptools`, `wheel`, `setuptools_scm` for auto-versioning

  - Copy the one for [mvdef](https://github.com/lmmx/dx/blob/master/pyproject.toml)

  - Versioning is incremented by git tags (see [the tags for mvdef](https://github.com/lmmx/mvdef/tags)
    for examples). These allow you to do 'releases' (again see
    [mvdef](https://github.com/lmmx/mvdef/releases))

    - The call to `git tag` has the format
      ```sh
      git tag -a "v$INCREMENTED" -m "$TAG_MESSAGE"
      ```
      where:
      - `$INCREMENTED` is the next version number (e.g. `0.1.2` is the next after `0.1.1`), and it's
        preceded by "v"
      - `$TAG_MESSAGE` is a description of the code state at the time it's tagged (similar to a
        git commit message, an empty or missing git tag message is not allowed).

  </p>
- [ ] `echo > requirements.txt` (if you haven't written any code yet, otherwise list requirements for pip)

- [ ] `setup.py`
  <details><summary><em>Details/examples:</em></summary>
  <p>

  - Handles the metadata for pip installation
  - Copy an example like [dx](https://github.com/lmmx/dx/blob/master/setup.py)
    - Change the [classifiers](https://pypi.org/classifiers/) for 'intended audience', license, and so on,
      to match your project
    - `find_packages` will auto-detect the package inside `src`
    - If you want command-line entrypoints these can be added (e.g.
      [mvdef has 4 such `console_scripts`](https://github.com/lmmx/mvdef/blob/master/setup.py))
    - The `version_scheme` interprets the
      [`git tag`](https://git-scm.com/book/en/v2/Git-Basics-Tagging) to auto-version
      the package accordingly
      - I use helper functions `retag_republish_major`/minor/micro to automate the
        simultaneous git tag and PyPi republish steps, see
        [[Rebuild Python package for PyPi and republish]] for code/further details
  - Alternatively you can use [`setup.cfg`](https://setuptools.readthedocs.io/en/latest/setuptools.html#setup-cfg-only-projects)
    ([PEP 517](https://www.python.org/dev/peps/pep-0517/)) but note that to be compatible with
    editable pip installs you will need a minimal `setup.py` (just to call `setuptools.setup()`
    if `__name__ == "__main__"`)
    - See screed’s example of [`setup.cfg`](https://github.com/dib-lab/screed/blob/latest/setup.cfg) and
      [minimal `setup.py`](https://github.com/dib-lab/screed/blob/latest/setup.py)
      ([via](http://ivory.idyll.org/blog/2021-transition-to-pyproject.toml-example.html))

  </p>
## Package source code

Paths in the following sections are under `src/pkgname` (replacing 'pkgname' with your package)

- `share` indicates `/src/pkgname/share`

- [ ] **Handling paths to directories**

  <details><summary><em>More details:</em></summary>
  <p>

  - Create modules for each section (e.g. `share`, `dataset`, `model`) as well as a top-level
    `__init__.py` and any computation for things to be exported into the main namespace there
    in `utils.py` (but do not crowd this directory with anything else!)

  </p>

- [ ] **Organising different types of data**

  <details><summary><em>More details:</em></summary>
  <p>
  
  - Make a deliberate plan about where your data will go within the package, not just the first place
    that comes to mind.
    - Does it really need to be elsewhere on your system? (You can exclude it from
      the distributed package easily)
  
  - Keep data separate from computation on that data
    - `src` contains both but not in the same subdirectories
  
  - Keep fixed data files used for computation in `share/data`
    - This will be included in the distributed package via `setup.py` by setting `include_package_data=True` in `setuptools.setup()`
  
  - Keep artifacts [outputs computed from running your package code] in `store/`
    - This will be excluded from the distributed package via `.gitignore` by the line `**/store/*`
  
  - Don't put data at the top-level (above `src`) outside the package, your code won't be able to
    interact with it properly (by exposing directory paths from `__init__.py` files)
    - [as done for `dx` in `share/data/__init__.py`](https://github.com/lmmx/dx/blob/master/src/dx/share/data/__init__.py)
      
      ```py
      from . import __path__ as _dir_nspath
      from pathlib import Path as _Path
      
      __all__ = ["dir_path"]
      
      dir_path = _Path(list(_dir_nspath)[0])
      ```
      
      which is then provided to the `share.scraper.parse_topics` module:
      
      ```py
      from ..data import dir_path as data_dir
      ```
  
  </p>

## GitHub

Once you've done initial set up for your project locally, go to GitHub and create a repo,
copy the description you put in your README to the description

<details><summary><em>More details</em></summary>

- If it's for a specific organisation (e.g. the engine to drive a website) put it there rather than your
  personal account

Immediately I run these steps (comments are my bashrc aliases)

- There is a gotcha on newer accounts whose default git branch
  [has been renamed](https://github.com/github/renaming) to `main`.
  Either [change your default branch name](https://github.com/settings/repositories) back to 'master' or
  modify to suit your default branch name.
- GitHub added an extra line to their default suggested workflow, to explicitly declare the branch
  name, but this is unnecessary (I think just to alert users to the enforced changed defaults) as
  the line which pushes to the branch includes a branch name and implicitly sets it up for use
  - [This change was introduced quietly in September 2020 back before the default branch name had changed](https://twitter.com/permutans/status/1305163223004516353)

</details>

<details><summary><em>Code snippet to set up the new package repo</em></summary>

```sh
git add --all # gadd
git commit -m "Initial commit" # gcmmtinit
git remote add origin git@github.com:lmmx/pkgname.git # gorigadd pkgname
git push -u origin master # gpushu
git tag -a "v0.0.1" -m "Initial tag"
git push origin "v0.0.1"
```

</details>

## Local environment

- [ ] Create a conda environment for local "editable" pip installation

  <details><summary><em>More details</em></summary>
  
  Having set up a git repo and put a working Python package in it, we can install the package to
  a conda environment with `pip install -e .` (e for
  [`--editable`](https://pip.pypa.io/en/stable/reference/pip_install/#install-editable))
  
  ```sh
  conda create -n pkgname_edit python # gives python=3.9
  conda activate pkgname_edit # conda deactivate first if needed
  pip install -e .
  ```
  
  </details>
