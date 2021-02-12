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

However the problem here is there's no `configure` for `libavcodec` alone. That leaves 2 options:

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
