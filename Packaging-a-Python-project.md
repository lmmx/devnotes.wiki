- `git init`

- `.gitignore`, see examples:
  - [pyx-sys](https://github.com/lmmx/pyx-sys/blob/master/.gitignore) and [mvdef](https://github.com/lmmx/mvdef/blob/master/.gitignore)
    - packaged projects with vim swap files and Python build/dist artifacts (`build`, `dist`, `.eggs` etc.)
  - [dx](https://github.com/lmmx/dx/blob/master/.gitignore)
    - a packaged project as above, also with `store/` and `tmp/` data directories
  - [emoji-liif](https://github.com/lmmx/emoji-liif/blob/master/.gitignore) with Jupyter notebooks

- `README.md`
  - title e.g. "# myproject" (add a brief description, copy this to the GitHub repo description)
  - sections "## Usage" and "## Requirements"

- LICENSE
  - If you haven't pushed to GitHub yet, copy a LICENSE (the text will be detected)
    - E.g. from [dx](https://github.com/lmmx/dx/blob/master/LICENSE) (click 'Raw' to get plain text)

- pyproject.toml
  - Handles the requirements for building binaries/wheels to ship (not required for package users),
    namely `setuptools`, `wheel`, `setuptools_scm` for auto-versioning
  - Copy the one for [mvdef](https://github.com/lmmx/dx/blob/master/pyproject.toml)
  - Versioning is incremented by git tags (see [the tags for mvdef](https://github.com/lmmx/mvdef/tags)
    for examples). These allow you to do 'releases' (again see
    [mvdef](https://github.com/lmmx/mvdef/releases))

- `echo > requirements.txt` (if you haven't written any code yet, otherwise list requirements for pip)

- setup.py
  - Handles the metadata for pip installation
  - Copy an example like [dx](https://github.com/lmmx/dx/blob/master/setup.py)
    - Change the [classifiers](https://pypi.org/classifiers/) for 'intended audience', license, and so on,
      to match your project
    - The `version_scheme` interprets the git tag to auto-version upon each new tag
      (see [guide](https://git-scm.com/book/en/v2/Git-Basics-Tagging))
