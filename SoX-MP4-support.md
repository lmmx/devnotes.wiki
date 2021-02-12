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

- "These can be compiled yourself, they may turn up on searches of the internet
  or may be included with other MP3 applications already installed
  on your system. Try searching for `libmp4ffmpeg.dylib` and `libffmpeg.dylib`."
  - The 32-bit versions will not be likely to be found on a 64-bit system I'd presume,
    but may be available online (but I’d rather just build myself)

- Obtain the latest FFMPEG source code from approprate locations.
  ([GitHub](https://github.com/FFmpeg/FFmpeg)
  or [FFMPEG](https://ffmpeg.org/download.html) or
  [FFMPEG git tree](https://git.ffmpeg.org/ffmpeg.git))

  ```sh
  cd ffmpeg/libavcodec/
  ./configure CFLAGS="-arch i386 -m32" LDFALGS="-arch i386"
  make
  sudo make install
  ```
