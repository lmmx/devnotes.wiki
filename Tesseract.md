- [GitHub source for Tesseract](https://github.com/tesseract-ocr/tesseract)
- [Tesseract docs: 'tessdoc'](https://github.com/tesseract-ocr/tessdoc)
- Install new languages via `apt` as `tesseract-ocr-{lang}` where `{lang}` is the language code or `all`
  - Oddly, `grc` (Ancient Greek) doesn't exist here, but `ell` is Modern Greek. It doesn't seem to be in `all` either (see the dependency list with `apt show`)
  - run as `tesseract input.png out -l eng+ell` etc.
- After installing, use `pip install pytesseract` and set `lang` to the `-l` string as a parameter

There are multiple interfacing functions to [pytesseract](https://github.com/madmaze/pytesseract):

- `pytesseract.image_to_boxes`
  - the bounding boxes are for entire words
- `pytesseract.image_to_data`
  - these are per-letter bounding boxes
  - it's more readable to [use `io.StringIO` to wrap](https://stackoverflow.com/a/43312861/2668831) this string in the argument to `pandas.read_csv` with `sep="\t"` to load into a DF (that can be [paged with `pydoc`](https://github.com/lmmx/devnotes/wiki/Tabulated-pager-cheat-sheet-and-paging-lists-and-Pandas-DataFrames-with-pydoc's-pager))
  - [this](https://stackoverflow.com/questions/20831612/getting-the-bounding-box-of-the-recognized-words-using-python-tesseract) page suggests supplying `pytesseract.Output.DICT` as the output type (I didn't try this yet...)
  - "conf is the model's confidence for the prediction for the word within that bounding box. If conf is -1, that means that the corresponding bounding box contains a block of text, rather than just a single word."
- `pytesseract.image_to_osd`
  - OSD stands for 'orientation and script' detection
  - see [Combined Script and Page Orientation Estimation using the Tesseract OCR engine](https://tesseract-ocr.github.io/docs/Combined_Orientation_and_Script_Detection_using_the_Tesseract_OCR_Engine.pdf)
- `pytesseract.image_to_string`
  - this is the transcribed string, i.e. conjoined OCR-detected characters, with spaces

The `image_to_osd` function fails for me as the `apt`-packaged version is 4.0.0, and there is a [documented](https://github.com/tesseract-ocr/tesseract/issues/1702) bug which raises an error for the wrapper and prevents the OSD function from returning.

The issue was resolved in version 4.1.1 (commit [a209a6...](https://github.com/tesseract-ocr/tesseract/commit/a209a6b4b503c6ada4ce6eb257fde2b76c47f771) took place on 20 Oct 2019, and glancing at the [releases](https://github.com/tesseract-ocr/tesseract/releases) this was the next and most recent one) in December 2019.

To get version 4.1.1, you need to build from source as the Ubuntu PPA on `apt` doesn't provide it, and [searching for 'tesseract'](https://launchpad.net/ubuntu/+ppas?name_filter=tesseract) on the launchpad PPA listings brings up a development PPA with v5.0 and a packaged `leptonlib`

- Before downloading this leptonlib (which is v1.78, the latest is 1.80) you can 'view package details' and download the `.deb` from [here](https://launchpad.net/~alex-p/+archive/ubuntu/tesseract-ocr-devel/+packages)
  - check `cat /etc/os-release` if you need to check what version of Ubuntu your OS is based on, if not given in `lsb_release -a`, in my case this is `bionic`
- If you scroll to the section on 'built packages' under 'package details' you can see this is actually a dev version of the library which is packaged and available in `apt` already! The package name is `liblept5` and it doesn't show up in `apt search` as its description is just "image processing library".
  - This isn't mentioned on the Leptonica website, though [a 2008 version of the docs](http://www.leptonica.org/vs2008doc/downloading-binaries.html) does mention the name `liblept` as being its shortname.

So in short, to satisfy the Leptonica dependency:

```sh
sudo apt install liblept5
```

On my computer this is already satisfied, I presume it came with the distro. So the dependency is met, the docs for tesseract compilation also suggest you should get the dev library:

```sh
sudo apt-get install libleptonica-dev
```

"but if you are using an oldish version of Linux you will need to build from source"

The rest of the dependencies are listed [at the tesseract docs](https://tesseract-ocr.github.io/tessdoc/Compiling.html) and were all already met on my machine.

I also installed the developer tools:

```sh
sudo apt install libtesseract-dev
```

There is **no link** to the compilation instructions but there is a [video]() in which the link can be read off the URL bar (lol).

The video shows the maintainer following the guide in the tesseract wiki, this page now redirects to the 'Compiling' docs page

The link to git compilation instructions initiates a download, but can be viewed as a web page on GitHub:

- [Installing Tesseract from Git](https://github.com/tesseract-ocr/tessdoc/blob/master/Compiling-%E2%80%93-GitInstallation.md)

Linux.com gives [a very swift guide](https://www.linux.com/training-tutorials/using-tesseract-ubuntu/) to what is made to look quite complex, but it may be out of date (from 2016)

To install everything (man pages and training tool dependencies):

```sh
sudo apt-get install automake ca-certificates g++ git libtool libleptonica-dev make pkg-config
sudo apt-get install --no-install-recommends asciidoc docbook-xsl xsltproc
sudo apt-get install libpango1.0-dev
```

I'm going to install into `~/opt/` and I'm going to clone the branch for the latest release using `--branch` (in this case `4.1.1`) and just the most recent commit with `--depth 1` (to avoid storing a large commit history on disk):

```sh
cd ~/opt
git clone --depth 1  https://github.com/tesseract-ocr/tesseract.git --branch 4.1.1 --single-branch
```

Specifying the branch to be a specific release gives the message:

> You are in 'detached HEAD' state. You can look around, make experimental
> changes and commit them, and you can discard any commits you make in this
> state without impacting any branches by switching back to a branch.

This is fine, ignore it. If you just clone master you currently get the v5 alpha.

```sh
cd tesseract/
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```

The `make` step takes a while...