SoX lists MP4 support on [its features page](http://sox.sourceforge.net/Docs/Features):

> MP4, AAC, AC3, WAVPACK, AMR-NB files (with optional ffmpeg library)

So install `ffmpeg`:

```sh
sudo apt install ffmpeg
```

To check the formats `sox` and ffmpeg will read:

```sh
sox --help-format all
ffmpeg -formats
ffmpeg -codecs
```

- `ffmpeg -formats` gives a line:

  ```
    E mp4             MP4 (MPEG-4 Part 14)
  ```

  in which the `E` indicates "[Muxing](https://en.wikipedia.org/wiki/Multiplexing) supported"

To test out the support:

```sh
sox output.mp4 output.wav
```
⇣
```STDERR
sox FAIL formats: no handler for file extension `mp4'
```

or even simply use the `play` utility SoX provides:

```sh
play output.mp4
```
⇣
```STDERR
play WARN alsa: can't encode 0-bit Unknown or not applicable
play FAIL formats: no handler for file extension `mp4'
```

---

Since `sox` doesn't work with `ffmpeg` to read MP4 'out of the box' (i.e. from pre-built binary)
we will follow [this suggestion](https://stackoverflow.com/a/3658719/2668831):

> Yes..sox has support for mp4, m4p, & m4a. They're marked as optional in the pdf manual. Perhaps one
> has to compile sox from the source files e.g. the sox(version number).tar.gz source package...unpack
> it using an archive manager, then do something like make, make install, etc... while including the
> additional option for the mp4 types of files. Checkout the README file in the package to make sure.

First remove the `apt`-installed binary and any other libraries it pulled in:

```sh
sudo apt purge --autoremove sox
```
⇣
```STDERR
The following packages will be REMOVED
  libsox-fmt-alsa* libsox-fmt-base* libsox3* sox*
```

The source code can be downloaded from the repo as

```sh
git clone https://git.code.sf.net/p/sox/code sox-code
```

in which the `README.osx` (by which they mean Unix, i.e. OSX and Linux)

In an appendix, the README says:

> Appendix - MP3 Support
> ----------------------
> 
> SoX contains support for reading and writing MP3 files but does not ship
> with the dylib's that perform decoding and encoding of MP3 data because
> of patent restrictions.  For further details, refer to:
> 
> [https://en.wikipedia.org/wiki/MP3#Licensing_and_patent_issues](https://en.wikipedia.org/wiki/MP3#Licensing_and_patent_issues)
> 
> MP3 support can be enabled by placing Lame encoding library and/or
> MAD decoding library into a standard library search location such
> as `/usr/lib` or set `LTDL_LIBRARY_PATH` to location.
> 
> These can be compiled yourself, they may turn up on searches of the internet
> or may be included with other MP3 applications already installed
> on your system. Try searching for `libmp3lame.dylib` and `libmad.dylib`.
> 
> Obtain the latest Lame and MAD source code from approprate locations.
> 
> - [Lame MP3 encoder](http://lame.sourceforge.net)
> - [MAD MP3 decoder](http://www.underbit.com/products/mad)
> 
> If your system is setup to compile software, then the following commands
> can be used.  Note: since SoX is distributed as a 32-bit i386 binary,
> the library must match that format as well:
> 
> ```sh
> cd lame-398-2
> ./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386"
> make
> sudo make install
> 
> 
> cd libmad-0.15.1b
> ./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386"
> make
> sudo make install
> ```

The `-m32` flag to `gcc` is mentioned [here](https://stackoverflow.com/a/3328054/2668831)
in a suggestion of the unusual format:

```sh
CPPFLAGS=-m32 ./configure ...
```

and then below this a longer suggestion:

```sh
./configure --build=i686-pc-linux-gnu "CFLAGS=-m32" "CXXFLAGS=-m32" "LDFLAGS=-m32"
```

which has the `CXXFLAGS` parameter set too. The suggestion we got for MP3s just had `CFLAGS` and `LDFLAGS`

```sh
./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386"
```

(Come back here if the configure step encounters problems)

So even though it's not stated, we can compare this instruction to the listing for MP3 on
[the features page](http://sox.sourceforge.net/Docs/Features):

> MP2/MP3 (with optional libmad, libtwolame and libmp3lame libraries)

To get MP4 support for SoX we’ll need to compile 32-bit i386 binaries and statically link them
[somewhere](https://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html#AEN80) SoX can find them
like `/usr/lib/`.

So by rephrasing the MP3 instructions, we can surmise that the requirements for MP4 will be something like:

- "placing FFMPEG encoding library and/or FFMPEG decoding library into a standard library search location such
  as `/usr/lib` or set `LTDL_LIBRARY_PATH` to location."
  - FFMPEG “offers MPEG-4 Part 2 video encoder under LGPL, and MPEG-4 Part 10 through libx264 under GPL”
    ([via](https://stackoverflow.com/a/11169697/2668831))
    - x264 [“is just an encoder”](https://en.wikipedia.org/wiki/List_of_open-source_codecs)
      (like LAME is for MP3)
    - “Codecs in the libavcodec library from the FFmpeg project [include] MPEG-4 part 2”
    - “Decoders in the libavcodec library [include] H.264” (like MAD is for MP3)
  - The FFMPEG source code includes 7 libraries:
    ```
    libavcodec libavformat libavutil libavfilter libavdevice libswresample libswscale
    ```
  - Of these, `libavcodec` is the only encoding/decoding library, but `libavformat` sounds important too(?)
    - In fact, the SoX suggestion was to install the ffmpeg library, so we should do that (and
      therefore build all of the sub-libraries) not just `libavcodec`.
    - I checked with the FFMPEG-gers and they confirmed "you might not want to bring in FFMPEG's
      libraries if all you want is audio resampling etc". That is, there will be many libraries
      that get built and put in `/usr/lib/i386-linux-gnu/`

- "These can be compiled yourself, they may turn up on searches of the internet
  or may be included with other MP3 applications already installed
  on your system. Try searching for `libmp4ffmpeg.dylib` and `libffmpeg.dylib`."
  - The 32-bit versions will not be likely to be found on a 64-bit system I'd presume,
    but may be available online (but I’d rather just build myself)
  - My system already has i386 packages in `/usr/lib/i386-linux-gnu/`
    but while it has `/usr/lib/x86_64-linux-gnu/libavcodec.so.58` there is no
    `/usr/lib/i386-linux-gnu/libavcodec.so.58` (so I would expect it to turn up here
    after installation and can remove this specific file to uninstall).

- Obtain the latest FFMPEG source code from approprate locations.
  ([GitHub](https://github.com/FFmpeg/FFmpeg)
  or [FFMPEG](https://ffmpeg.org/download.html) or
  [FFMPEG git tree](https://git.ffmpeg.org/ffmpeg.git))

  ```sh
  git clone https://github.com/FFmpeg/FFmpeg ffmpeg_i386
  cd ffmpeg_i386/libavcodec
  ./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386"
  make
  sudo make install
  ```

However a problem arises: there's no `configure` for `libavcodec` alone! That leaves 2 options:

- Build `ffmpeg` from source but add a bunch of flags that prevent installing all libraries (?)
- Install from APT: `apt install libavcodec-extra:i386` (use `--dry-run` to just see what would change)

For reference, here's the current output of `ffmpeg`:

<details><summary>STDERR output of ffmpeg</summary>

<p>

```STDERR
ffmpeg version 4.2.4-1ubuntu0.1 Copyright (c) 2000-2020 the FFmpeg developers
  built with gcc 9 (Ubuntu 9.3.0-10ubuntu2)
  configuration: --prefix=/usr --extra-version=1ubuntu0.1 --toolchain=hardened --libdir=/usr/lib/x86_64-linux-gnu --incdir=/usr/include/x86_64-linux-gnu --arch=amd64 --enable-gpl --disable-stripping --enable-avresample --disable-filter=resample --enable-avisynth --enable-gnutls --enable-ladspa --enable-libaom --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libcodec2 --enable-libflite --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libgme --enable-libgsm --enable-libjack --enable-libmp3lame --enable-libmysofa --enable-libopenjpeg --enable-libopenmpt --enable-libopus --enable-libpulse --enable-librsvg --enable-librubberband --enable-libshine --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libssh --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx265 --enable-libxml2 --enable-libxvid --enable-libzmq --enable-libzvbi --enable-lv2 --enable-omx --enable-openal --enable-opencl --enable-opengl --enable-sdl2 --enable-libdc1394 --enable-libdrm --enable-libiec61883 --enable-nvenc --enable-chromaprint --enable-frei0r --enable-libx264 --enable-shared
  WARNING: library configuration mismatch
  avcodec     configuration: --prefix=/usr --extra-version=1ubuntu0.1 --toolchain=hardened --libdir=/usr/lib/x86_64-linux-gnu --incdir=/usr/include/x86_64-linux-gnu --arch=amd64 --enable-gpl --disable-stripping --enable-avresample --disable-filter=resample --enable-avisynth --enable-gnutls --enable-ladspa --enable-libaom --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libcodec2 --enable-libflite --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libgme --enable-libgsm --enable-libjack --enable-libmp3lame --enable-libmysofa --enable-libopenjpeg --enable-libopenmpt --enable-libopus --enable-libpulse --enable-librsvg --enable-librubberband --enable-libshine --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libssh --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx265 --enable-libxml2 --enable-libxvid --enable-libzmq --enable-libzvbi --enable-lv2 --enable-omx --enable-openal --enable-opencl --enable-opengl --enable-sdl2 --enable-libdc1394 --enable-libdrm --enable-libiec61883 --enable-nvenc --enable-chromaprint --enable-frei0r --enable-libx264 --enable-shared --enable-version3 --disable-doc --disable-programs --enable-libaribb24 --enable-liblensfun --enable-libopencore_amrnb --enable-libopencore_amrwb --enable-libtesseract --enable-libvo_amrwbenc
  libavutil      56. 31.100 / 56. 31.100
  libavcodec     58. 54.100 / 58. 54.100
  libavformat    58. 29.100 / 58. 29.100
  libavdevice    58.  8.100 / 58.  8.100
  libavfilter     7. 57.100 /  7. 57.100
  libavresample   4.  0.  0 /  4.  0.  0
  libswscale      5.  5.100 /  5.  5.100
  libswresample   3.  5.100 /  3.  5.100
  libpostproc    55.  5.100 / 55.  5.100
Hyper fast Audio and Video encoder
usage: ffmpeg [options] [[infile options] -i infile]... {[outfile options] outfile}...

Use -h to get full help or, even better, run 'man ffmpeg'
```

</p>

</details>

and a quick way to backup a list of your installed libraries

<details><summary>Shell script to back up a list of installed libraries</summary>

<p>

```sh
ls /usr/lib > ./usr_lib_list.txt
ls /usr/lib/i386-linux-gnu > ./usr_lib_i386_list.txt
ls /usr/lib/x86_64-linux-gnu > ./usr_lib_x86_list.txt
```

</p>

</details>

and here's what was installed:

<details><summary>apt output for "libavcodec-extra:i386"</summary>

<p>

```STDERR
The following additional packages will be installed:
  i965-va-driver:i386 intel-media-va-driver:i386 libaom0:i386 libaribb24-0:i386 libavcodec-extra58:i386 libavutil56:i386 libblkid1:i386 libcairo-gobject2:i386 libcairo2:i386 libcodec2-0.9:i386 libdatrie1:i386 libfontconfig1:i386
  libfreetype6:i386 libfribidi0:i386 libgdk-pixbuf2.0-0:i386 libglib2.0-0:i386 libgomp1:i386 libgraphite2-3:i386 libgsm1:i386 libharfbuzz0b:i386 libicu66:i386 libigdgmm11:i386 libjbig0:i386 libjpeg-turbo8:i386 libjpeg8:i386
  liblzma5:i386 libmount1:i386 libmp3lame0:i386 libnuma1:i386 libogg0:i386 libopencore-amrnb0:i386 libopencore-amrwb0:i386 libopenjp2-7:i386 libopus0:i386 libpango-1.0-0:i386 libpangocairo-1.0-0:i386 libpangoft2-1.0-0:i386
  libpcre2-8-0:i386 libpcre3:i386 libpixman-1-0:i386 libpng16-16:i386 librsvg2-2:i386 librsvg2-common:i386 libselinux1:i386 libshine3:i386 libsnappy1v5:i386 libsoxr0:i386 libspeex1:i386 libswresample3:i386 libthai0:i386 libtheora0:i386
  libtiff5:i386 libtwolame0:i386 libuuid1:i386 libva-drm2:i386 libva-x11-2:i386 libva2:i386 libvdpau1:i386 libvo-amrwbenc0:i386 libvorbis0a:i386 libvorbisenc2:i386 libvpx6:i386 libwavpack1:i386 libwebp6:i386 libwebpmux3:i386
  libx264-155:i386 libx265-179:i386 libxcb-render0:i386 libxcb-shm0:i386 libxml2:i386 libxrender1:i386 libxvidcore4:i386 libzvbi0:i386 mesa-va-drivers:i386 mesa-vdpau-drivers:i386 ocl-icd-libopencl1:i386 va-driver-all:i386
  vdpau-driver-all:i386
Suggested packages:
  i965-va-driver-shaders:i386 opus-tools:i386 librsvg2-bin:i386 speex:i386 libvdpau-va-gl1:i386 nvidia-vdpau-driver:i386 nvidia-legacy-340xx-vdpau-driver:i386 nvidia-legacy-304xx-vdpau-driver:i386
The following NEW packages will be installed
  i965-va-driver:i386 intel-media-va-driver:i386 libaom0:i386 libaribb24-0:i386 libavcodec-extra:i386 libavcodec-extra58:i386 libavutil56:i386 libblkid1:i386 libcairo-gobject2:i386 libcairo2:i386 libcodec2-0.9:i386 libdatrie1:i386
  libfontconfig1:i386 libfreetype6:i386 libfribidi0:i386 libgdk-pixbuf2.0-0:i386 libglib2.0-0:i386 libgomp1:i386 libgraphite2-3:i386 libgsm1:i386 libharfbuzz0b:i386 libicu66:i386 libigdgmm11:i386 libjbig0:i386 libjpeg-turbo8:i386
  libjpeg8:i386 liblzma5:i386 libmount1:i386 libmp3lame0:i386 libnuma1:i386 libogg0:i386 libopencore-amrnb0:i386 libopencore-amrwb0:i386 libopenjp2-7:i386 libopus0:i386 libpango-1.0-0:i386 libpangocairo-1.0-0:i386 libpangoft2-1.0-0:i386
  libpcre2-8-0:i386 libpcre3:i386 libpixman-1-0:i386 libpng16-16:i386 librsvg2-2:i386 librsvg2-common:i386 libselinux1:i386 libshine3:i386 libsnappy1v5:i386 libsoxr0:i386 libspeex1:i386 libswresample3:i386 libthai0:i386 libtheora0:i386
  libtiff5:i386 libtwolame0:i386 libuuid1:i386 libva-drm2:i386 libva-x11-2:i386 libva2:i386 libvdpau1:i386 libvo-amrwbenc0:i386 libvorbis0a:i386 libvorbisenc2:i386 libvpx6:i386 libwavpack1:i386 libwebp6:i386 libwebpmux3:i386
  libx264-155:i386 libx265-179:i386 libxcb-render0:i386 libxcb-shm0:i386 libxml2:i386 libxrender1:i386 libxvidcore4:i386 libzvbi0:i386 mesa-va-drivers:i386 mesa-vdpau-drivers:i386 ocl-icd-libopencl1:i386 va-driver-all:i386
  vdpau-driver-all:i386
```

</p>

</details>

To check what changed (what was installed) by this command, run

```sh
diff <(ls /usr/lib/i386-linux-gnu/) <(cat usr_lib_i386_list.txt) | grep -E "^<"
```

The following line of output indicates the file `/usr/lib/i386-linux-gnu/libavcodec.so.58` exists (i.e. version 58 of libavcodec):

```STDOUT
< libavcodec.so.58
```

- (There should be nothing uninstalled, i.e. changing the last argument to `"^>"` should give nothing)

Additionally, no non-i386 libraries should've changed. These should give nothing:

```sh
diff <(ls /usr/lib/x86_64-linux-gnu/) <(cat usr_lib_x86_list.txt)
diff <(ls /usr/lib/) <(cat usr_lib_list.txt)
```

The point of all of this was so SoX would be able to use them.

First I tried to just re-install it and check if anything changed (I didn't expect it to,
as it was pre-built so obviously could not find the statically linked libraries I just installed)
then I moved on to build from source:

- There is a `configure.ac` file but no `configure` script so we run `autoconf`
  ([via](https://unix.stackexchange.com/a/158961/89254))

I'd expect something like this:

```sh
cd sox-code
autoconf
./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386"
make
sudo make install
```

The file `osxbuild` is a little more complex (and specific to OSX) but involves:

```sh
autoreconf -i
```

- The `-i` is for "install" and means the missing auxiliary files (in particular `configure` will be
  "installed" to the directory, i.e. created there)

so first get `autoreconf` from `autoconf`:

```sh
apt install autoconf
```

- We get the same error twice: _Libtool library used but 'LIBTOOL' is undefined_
  - It suggests to put `LT_INIT` in `configure.ac` or to check its definition is in `aclocal`'s
    search path
  - Inspecting `configure.ac`, the variable `LT_INIT` is set as `LT_INIT([win32-dll])`, clearly
    wrong!

So it seems the standard version of `sox` is Mac-only, boo. However this just means that it can't
be how the Ubuntu-distributed binaries were built, which means that we must be able to get their
source tarballs from launchpad and build those instead, never mind the official repo.

By following the upstream link from [the sox package in Ubuntu](https://launchpad.net/ubuntu/+source/sox)
to [the sox project](https://launchpad.net/sox) to the
[repo for sox](https://code.launchpad.net/~spvkgn/sox/+git/sox)

...but this has the same problem, the `LT_INIT` line says "win32-dll"...

Another option is [to download the package source](https://askubuntu.com/questions/28372/how-do-i-get-and-modify-the-source-code-of-packages-installed-through-apt-get)
through APT (into the current working directory)

```sh
cd ~/opt
apt-get source sox
```

However I get the error that I "don't have src URIs" in `/etc/apt/sources.list`

- I'm on Mint 20.1 Ulyssa with an Ubuntu 20.04 Focal Fossa base

- [This](https://askubuntu.com/questions/496549/error-you-must-put-some-source-uris-in-your-sources-list#857433)
  suggests `software-properties-gtk` (available as "Software Sources" in the menu),
  which has an option for "Source code repositories", which when set to use updates
  the APT cache.

  - For me this did not update the `sources.list` file, I added
    [an answer with my alternative](https://askubuntu.com/a/1315897/266014)

    ```
    deb http://archive.ubuntu.com/ubuntu/ focal main restricted universe multiverse
    deb-src http://archive.ubuntu.com/ubuntu/ focal main restricted universe multiverse
    
    deb http://archive.ubuntu.com/ubuntu/ focal-updates main restricted universe multiverse
    deb-src http://archive.ubuntu.com/ubuntu/ focal-updates main restricted universe multiverse
    
    deb http://archive.ubuntu.com/ubuntu/ focal-security main restricted universe multiverse
    deb-src http://archive.ubuntu.com/ubuntu/ focal-security main restricted universe multiverse
    
    deb http://archive.ubuntu.com/ubuntu/ focal-backports main restricted universe multiverse
    deb-src http://archive.ubuntu.com/ubuntu/ focal-backports main restricted universe multiverse
    
    deb http://archive.canonical.com/ubuntu focal partner
    deb-src http://archive.canonical.com/ubuntu focal partner
    ```

- Upon running `apt-get source sox` again, I now get notified:
  > NOTICE: 'sox' packaging is maintained in the 'Git' version control system at:
  > https://salsa.debian.org/multimedia-team/sox.git

- If we once again download the source code from the *real* packaged repo source:

  ```sh
  git clone https://salsa.debian.org/multimedia-team/sox.git sox-deb
  ```

- It turns out this is actually on the launchpad page (click the "Latest upload" then the tarball
  there has the same content as the git repo)

- We can see with `diff` that there is no difference (except of course that we get the `.git`
  directory in `sox-deb`). If you're doing this manually I'd go for the git repo for neatness,
  if automating efficiently go for the tarball and unpack it.

So once again uninstall `sox`:

```sh
sudo apt purge --autoremove sox
```

and now this repo has actually got some auxiliary files like `configure`, so no need to run
`autoreconf`, and we can use the original plan for installing:

```sh
cd sox-deb
./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386"
make
sudo make install
```

This time the `configure` step gives the following error (which was warned about earlier on!)

```STDERR
checking build system type... x86_64-unknown-linux-gnu
checking host system type... x86_64-unknown-linux-gnu
checking target system type... x86_64-unknown-linux-gnu
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /usr/bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking whether make supports nested variables... (cached) yes
checking for gcc... gcc
checking whether the C compiler works... no
configure: error: in `/home/louis/opt/sox-deb':
configure: error: C compiler cannot create executables
See `config.log' for more details
```

- We can see the error arises on the first 3 lines: `target system type` should not be
  `x86_64-unknown-linux-gnu`, we're targetting i386!
- `C compiler cannot create executables` is an error that arises when "cross-compiling",
  that is when compiling for a different target OS than the build/host system's (which
  here is compiling for 32-bit Linux while the host is 64-bit Linux).
- To overcome it, we need to supply the `configure` call with the information since it
  won't guess it from the `CFLAGS` (either of these are fine):

  ```sh
  --build=x86_64-pc-linux-gnu --host=x86_64-pc-linux-gnu --target=i386-pc-linux-gnu
  --build=x86_64-unknown-linux-gnu --host=x86_64-unknown-linux-gnu --target=i386-unknown-linux-gnu
  ```

This makes the full setup:

```sh
cd sox-deb
./configure CFLAGS="-arch i386 -m32" LDFLAGS="-arch i386" --build=x86_64-pc-linux-gnu --host=x86_64-pc-linux-gnu --target=i386-pc-linux-gnu
make
sudo make install
```

The `configure` call then gives:

```STDERR
checking build system type... x86_64-unknown-linux-gnu
checking host system type... x86_64-unknown-linux-gnu
checking target system type... i386-unknown-linux-gnu
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /usr/bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking whether make supports nested variables... (cached) yes
checking for x86_64-unknown-linux-gnu-gcc... no
checking for gcc... gcc
checking whether the C compiler works... no
configure: error: in `/home/louis/opt/sox-deb':
configure: error: C compiler cannot create executables
See `config.log' for more details
```

> Aside: a cool option to get around this is LXD [as here](https://stackoverflow.com/a/24697226/2668831)

I can silence the failing checks for `x86_64-unknown-linux-gnu-gcc` by omitting the `--build` and
`--host` flags, doing so doesn't stop the C compiler check failing though, which highlights the real
problem upon inspecting `config.log`:

```STDERR
configure:3677: checking whether the C compiler works
configure:3699: gcc -arch i386 -m32  -arch i386 conftest.c  >&5
gcc: error: i386: No such file or directory
gcc: error: i386: No such file or directory
gcc: error: unrecognized command line option '-arch'
gcc: error: unrecognized command line option '-arch'
```

and that's [because it's for OSX `gcc`](https://stackoverflow.com/a/4391256/2668831), which makes
sense as the original README I was reading from was for OSX

> The `-arch` option is part of the Apple extensions to `gcc`.  You need to use the `gcc` supplied
> by Apple's Developer Tools, `Xcode`.

checking `man` shows that it [should be `-march` instead](https://stackoverflow.com/a/8184661/2668831)

> The `-arch` option is only in the Apple-provided version of `gcc`. Change `CFLAGS` (which might be
> set via your environment, your makefile, or your configure options) so it uses `-march` or `-m32`
> instead.

This changes the `configure` call to:

```sh
./configure CFLAGS="-march=i386 -m32" LDFLAGS="-march=i386" --build=x86_64-pc-linux-gnu --host=x86_64-pc-linux-gnu --target=i386-pc-linux-gnu
```

and _finally_ a more interesting error appears in `config.log`:

```STDERR
configure:3677: checking whether the C compiler works
configure:3699: gcc -march=i386 -m32  -march=i386 conftest.c  >&5
/usr/bin/ld: cannot find Scrt1.o: No such file or directory
/usr/bin/ld: cannot find crti.o: No such file or directory
/usr/bin/ld: skipping incompatible /usr/lib/gcc/x86_64-linux-gnu/9/libgcc.a when searching for -lgcc
/usr/bin/ld: cannot find -lgcc
/usr/bin/ld: skipping incompatible /usr/lib/gcc/x86_64-linux-gnu/9/libgcc.a when searching for -lgcc
/usr/bin/ld: cannot find -lgcc
collect2: error: ld returned 1 exit status
```

Looking up these files `Scrt1.o` and `crti.o`, I found ([1](https://github.com/blacklabelops-legacy/rsnapshot/issues/4),
[2](https://github.com/hound-search/hound/issues/238)) they can be acquired from the package `musl-dev` (on APT), however
this usually seems to occur in Docker (Alpine Linux is a minimal Linux distro for application containers). I tried
installing it and it didn't change the error, so I uninstalled it again.

In fact, I can see the files were already there:

```sh
find / -iname "Scrt1.o" 2> /dev/null
find / -iname "crti.o" 2> /dev/null
```
⇣
```STDERR
/usr/lib/x86_64-linux-gnu/Scrt1.o
/usr/lib/x86_64-linux-gnu/crt1.o
```

This was also explored [here](https://stackoverflow.com/questions/54607496/how-to-add-a-directory-to-the-search-path-of-gcc-crti-o-not-found)
(this Q&A seems to suggest they come from `libc6-dev` but I'm not certain of this).

It suggests `gcc -print-search-dirs` to diagnose the search paths, which for me gives:

```sh
gcc -print-search-dirs | tr ":" "\n"
```
⇣
```STDOUT
install
 /usr/lib/gcc/x86_64-linux-gnu/9/
programs
 =/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/
libraries
 =/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/../lib/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../lib/
/lib/x86_64-linux-gnu/9/
/lib/x86_64-linux-gnu/
/lib/../lib/
/usr/lib/x86_64-linux-gnu/9/
/usr/lib/x86_64-linux-gnu/
/usr/lib/../lib/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../
/lib/
/usr/lib/
```

- There are a lot of lines here, the only important one is `/usr/lib/x86_64-linux-gnu/` (6th line from the last)

I also tried a completely unrelated cross-compilation [of `cgo`](https://stackoverflow.com/questions/38797098/cgo-cross-compile-failing-to-find-libraries):

> So the problem is that for the cross-compiler to properly find its headers and libraries it needs
> a [`--sysroot` option](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html), in your case
> `--sysroot /am335x_toolchain/` added both to CGO_CFLAGS and CGO_LDFLAGS.

By analogy we would change `/am335x_toolchain/` to `/usr/lib/x86_64-linux-gnu/`,
so the `configure` call would become:

```sh
./configure CFLAGS="-march=i386 -m32 --sysroot=/usr/lib/x86_64-linux-gnu/" LDFLAGS="-march=i386 --sysroot=/usr/lib/x86_64-linux-gnu/" --build=x86_64-pc-linux-gnu --host=x86_64-pc-linux-gnu --target=i386-pc-linux-gnu
```

...but this made no difference

Adding `-print-search-dirs` to the `CFLAGS` confirmed that `/usr/lib/x86_64-linux-gcc` is definitely
searched when looking for the files it says it can't find

```STDERR
configure:3677: checking whether the C compiler works
configure:3699: gcc -march=i386 -m32 -print-search-dirs  -march=i386 conftest.c  >&5
install: /usr/lib/gcc/x86_64-linux-gnu/9/
programs:
=/usr/lib/gcc/x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/i386-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/
libraries:
=/usr/lib/gcc/x86_64-linux-gnu/9/32/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/x86_64-linux-gnu/9/32/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/i386-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/../lib32/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../x86_64-linux-gnu/9/32/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../i386-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../lib32/:/lib/x86_64-linux-gnu/9/32/:/lib/i386-linux-gnu/:/lib/../lib32/:/usr/lib/x86_64-linux-gnu/9/32/:/usr/lib/i386-linux-gnu/:/usr/lib/../lib32/:/usr/lib/gcc/x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/i386-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../x86_64-linux-gnu/9/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../i386-linux-gnu/:/usr/lib/gcc/x86_64-linux-gnu/9/../../../:/lib/x86_64-linux-gnu/9/:/lib/i386-linux-gnu/:/lib/:/usr/lib/x86_64-linux-gnu/9/:/usr/lib/i386-linux-gnu/:/usr/lib/
configure:3703: $? = 0
configure:3741: result: no
```

If we split those lines of programs and libraries at the colons we get

```sh
tail --lines=+112 config.log | head -2 | tr ":" "\n"
```
⇣
```STDERR
programs
 =/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/i386-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/bin/
libraries
 =/usr/lib/gcc/x86_64-linux-gnu/9/32/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/x86_64-linux-gnu/9/32/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/i386-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/../lib32/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../x86_64-linux-gnu/9/32/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../i386-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../lib32/
/lib/x86_64-linux-gnu/9/32/
/lib/i386-linux-gnu/
/lib/../lib32/
/usr/lib/x86_64-linux-gnu/9/32/
/usr/lib/i386-linux-gnu/
/usr/lib/../lib32/
/usr/lib/gcc/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/i386-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../../x86_64-linux-gnu/lib/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../x86_64-linux-gnu/9/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../i386-linux-gnu/
/usr/lib/gcc/x86_64-linux-gnu/9/../../../
/lib/x86_64-linux-gnu/9/
/lib/i386-linux-gnu/
/lib/
/usr/lib/x86_64-linux-gnu/9/
/usr/lib/i386-linux-gnu/
/usr/lib/
```

Again there are a lot of lines, but notice that the one important line (`/usr/lib/x86_64-linux-gnu/`) is now missing!
Instead, there is `/usr/lib/i386-linux-gnu/`, which suggests two solutions could resolve this error:

1. Add `/usr/lib/x86_64-linux-gnu/` to the library search path
2. Add the i386 packages which provide these dependencies

As mentioned above, it appears that the files in question come from `libc6-dev`, which I verified
with:

```sh
dpkg -S crti.o
```
⇣
```STDOUT
libc6-dev:amd64: /usr/lib/x86_64-linux-gnu/crti.o
```

To get an i386 build of the package we just run

```sh
apt install libc6-dev:i386
```
⇣
```STDOUT
The following additional packages will be installed:
  libcrypt-dev:i386 linux-libc-dev:i386
Suggested packages:
  glibc-doc:i386
The following NEW packages will be installed
  libc6-dev:i386 libcrypt-dev:i386 linux-libc-dev:i386
```

...and now we have

```sh
find / -iname "Scrt1.o" 2> /dev/null
find / -iname "crti.o" 2> /dev/null
```
⇣
```STDOUT
/usr/lib/i386-linux-gnu/Scrt1.o
/usr/lib/x86_64-linux-gnu/Scrt1.o
/usr/lib/i386-linux-gnu/crt1.o
/usr/lib/x86_64-linux-gnu/crt1.o
```

...so I'd expect the `configure` call to work now...

```sh
./configure CFLAGS="-march=i386 -m32" LDFLAGS="-march=i386" --build=x86_64-pc-linux-gnu --host=x86_64-pc-linux-gnu --target=i386-pc-linux-gnu
```
⇣
```STDOUT
configure:3677: checking whether the C compiler works
configure:3699: gcc -march=i386 -m32  -march=i386 conftest.c  >&5
/usr/bin/ld: skipping incompatible /usr/lib/gcc/x86_64-linux-gnu/9/libgcc.a when searching for -lgcc
/usr/bin/ld: cannot find -lgcc
/usr/bin/ld: skipping incompatible /usr/lib/gcc/x86_64-linux-gnu/9/libgcc.a when searching for -lgcc
/usr/bin/ld: cannot find -lgcc
collect2: error: ld returned 1 exit status
```

So now we just need to get a compatible (presumably i386) `libgcc.a` file

```sh
dpkg -S libgcc.a
```
⇣
```STDOUT
libgcc-9-dev:amd64: /usr/lib/gcc/x86_64-linux-gnu/9/libgcc.a
```

So this suggests we also need:

```sh
apt install libgcc-9-dev:i386
```
⇣
```STDOUT
The following additional packages will be installed:
  gcc-9-base:i386 libasan5:i386 libitm1:i386 libquadmath0:i386 libubsan1:i386
The following NEW packages will be installed
  gcc-9-base:i386 libasan5:i386 libgcc-9-dev:i386 libitm1:i386 libquadmath0:i386
  libubsan1:i386
```

...and again run the `configure` call...

(The error didn't change: TODO add the `-print-search-dirs` again and continue...)

In fact, [the suggested approach](https://stackoverflow.com/a/60553661/2668831)
is to install 32-bit versions of the development libraries (not mentioned in the
sox README!)

```
sudo apt install gcc-multilib g++-multilib libc6-dev-i386
```