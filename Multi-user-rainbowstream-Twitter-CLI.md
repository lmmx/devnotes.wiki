- [rainbowstream.org](http://www.rainbowstream.org/)
- GitHub: [DTVD/rainbowstream](https://github.com/DTVD/rainbowstream)
  - [follow their installation guides, NB I use Python 3 and Linux]

# Guide

- Make a top-level folder
- Make per-username folders
- Go into one, run: `virtualenv -p /usr/bin/python3 venv`
  - creates subdirectory "venv" using Py3
  - leave one of these associated with each account (initialises at 14 MB)

```
source venv/bin/activate
pip install rainbowstream
rainbowstream
```

- multiuser workaround described [here](https://github.com/DTVD/rainbowstream/issues/54)
_TBC_

---

[spinneret](https://github.com/spin-systems/spinneret/)

- note to self tell these folk https://github.com/DTVD/rainbowstream/issues/54
  - fix the glitch to automate markdown behaviour though first