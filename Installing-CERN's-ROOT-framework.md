## Prerequisites

(Via [Elena Graverini's blog](http://www.graverini.net/elena/computing/physics-software/install-root/))

Prerequisites:

`sudo apt-get install build-essential git subversion dpkg-dev make g++ gcc binutils libx11-dev libxpm-dev libxft-dev libxext-dev`

Optional (recommended) prerequisites:

`sudo apt-get install gfortran libssl-dev libpcre3-dev libglu1-mesa-dev libglew-dev libftgl-dev libmysqlclient-dev libfftw3-dev libcfitsio3-dev graphviz-dev libavahi-compat-libdnssd-dev libldap2-dev python-dev libxml2-dev libkrb5-dev libgsl0-dev libqt4-dev`

Install font server and fonts for ROOT:

<pre>
sudo apt-get install xfs xfstt
sudo apt-get install t1-xfree86-nonfree ttf-xfree86-nonfree ttf-xfree86-nonfree-syriac xfonts-75dpi xfonts-100dpi
</pre>

## Installation

* <strike>Find the pro (production) version number on [root.cern.ch](https://root.cern.ch/drupal/content/downloading-root)</strike>
  * The developer of `xps` recommends 5.34.24 as of February 4th 2015
* Get the `source.tar.gz` file at ftp://root.cern.ch/root/root_v5.34.24.source.tar.gz
* Do not install in `/usr/` directory (`xps` developer advice via email) as a lot of available guides suggest

<pre>
gzip -dc root_v5.34.24.source.tar.gz | tar -xf -
mv root ~
cd ~/root
./configure --all
make -j N
</pre>

where N is the number of CPU cores on your machine (`cat /proc/cpuinfo | grep 'cpu cores'`)

* For Ubuntu 14.04 run:
  `sudo mkdir /usr/include/freetype && sudo cp /usr/include/freetype2/freetype.h /usr/include/freetype/freetype.h`
  * **If you're uninstalling don't forget to take this out too**

## Compile failure debug - manual provision of 'missing' files <br/><sup>(don't try this!)</sup>

<blockquote>The compilation of <code>xps</code> module from Bioconductor continued to fail for me, unable to find certain components of <code>ROOT</code>, so I manually added them. Check the relevant folders to your installation with <code>whereis root</code> after installing, or <code>whereis root | ls</code> to list the folder contents of the directory this command provides too, <code>/usr/include/root</code>.

<br /><br />
For me, the remaining files to download were <code>TMath.h</code>, <code>TRandom.h</code>, <code>TBranch.h</code>, <code>TLeaf.h</code>, <code>TFriendElement.h</code>, ...

<br /><br />
<pre>
sudo -i
cd /usr/include/root
wget https://root.cern.ch/root/html/TMath.h
wget https://root.cern.ch/root/html/TRandom.h
wget https://root.cern.ch/root/html/TBranch.h
wget https://root.cern.ch/root/html/TLeaf.h
wget https://root.cern.ch/root/html/TFriendElement.h
</pre>
<br />
... and at that point it wasn't a missing file that stopped the compile anymore, rather warnings appeared that variables were redefined and then the <code>TMath.h</code> threw errors about "*** does not name a type".

<br /><br />
I assume this meant the version I got (the most recent) was stable, but incomplete or changed (as in, it now omits these 5 files in favour of doing things differently, and that's why adding them back in manually trips the compile process up). Possibly why 5.34.24 is recommended despite v6 being labelled Pro(duction)
<br /><br />
<strong>Edit:</strong> the xps [README](www.bioconductor.org/packages/release/bioc/readmes/xps/README) explains the binary was compiled with 5.34.x so that's why v6 doesn't work
</blockquote>

### Removing Ubuntu's version of ROOT resolves `ld` errors in `make`

`sudo apt-get purge root-system root-system-bin root-system-common`
`export ROOTSYS=/home/louis/root`

Rerunning make with config as `./configure --prefix=/home/louis/` works

* I think the prefix flag is equivalent to setting the `ROOTSYS` variable before `make` (I was using multiple guides and forgot to set it, but it worked regardless)
* The [CERN ROOT installation from source page](https://root.cern.ch/drupal/content/installing-root-source) notes that `make install` is a "[NOOP](https://en.wikipedia.org/wiki/NOP)"... but it isn't installed unless you run this after `make`, so do it anyway

Last step is to add $ROOTSYS/bin to PATH - add `source ~/bin/thisroot.sh` to your `~/.bashrc` (assuming your .bashrc is already sourced in new terminals)

* For me, `ROOTSYS` is now set in shells. [The xps README](http://www.bioconductor.org/packages/release/bioc/readmes/xps/README) suggests you set it, but PATH isn't, so I proceeded to add the following to my .bashrc:

<pre>
export PATH=$ROOTSYS/bin:$PATH
export LD_LIBRARY_PATH=$ROOTSYS/lib:$LD_LIBRARY_PATH
</pre>

`ROOT` should now be operational, and able to compile `xps`...

* For some reason LD_LIBRARY_PATH doesn't get set but PATH does...? .bashrc is otherwise all working as expected

<pre>cd $ROOTSYS/tutorials`
root
root [0] .x demos.C
</pre>

If no errors appear, ROOT is working.

## Installing `xps`

I'd expect biocLite('xps') to fail as the binary was created with ROOT v.5.34.05... but the v5.34.24 was recommended by the maintainer so attempt it anyway:

<pre>
source("http://bioconductor.org/biocLite.R")
biocLite("xps")
</pre>

and it works :-)

* It's also possible to download from source and bypass Bioconductor by running `R CMD INSTALL xps_1.26.0.tar.gz`
* *RootTalk* Discussion Forums (including a [ROOT Support](https://root.cern.ch/phpBB3/viewforum.php?f=3&sid=ee0ac21adce1abf0a7af81ca81f1fd28) forum): https://root.cern.ch/phpBB3/