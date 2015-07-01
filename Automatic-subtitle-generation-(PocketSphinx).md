* Download [swig](http://www.swig.org/download.html) - `apt-get install swig` for ease
* Download [Sphinxbase](http://sourceforge.net/projects/cmusphinx/files/sphinxbase/5prealpha/sphinxbase-5prealpha.tar.gz/download) (currently v.5, check [<strike>sourceforge</strike>](http://cmusphinx.sourceforge.net/wiki/download) [GitHub](https://github.com/cmusphinx/pocketsphinx/) for latest)
  * `mv sphinxbase-XXXX sphinxbase; cd sphinxbase`
  * `./configure`
  * `make`
* Now its dependency is satisfied, add [PocketSphinx via GitHub](https://github.com/cmusphinx/pocketsphinx)
  * run `./autogen.sh`
  * `./configure`
  * `make clean all`

          ../../src/libpocketsphinx/.libs/libpocketsphinx.so: undefined reference to `cmd_ln_print_values_r'

  * <strike>`make check`</strike>
  * <strike>`sudo make install`</strike>

---

## Accurate subtitles (provided in text file) to .srt

* Install `maven2` and then build [sphinx4](https://github.com/cmusphinx/sphinx4)
* Make a test video clip, transcribe it manually, convert video to proper format:

`ffmpeg -i Short_clip.mp4 -acodec pcm_s16le -ac 1 -ar 16000 Short_clip.wav`

* Use [long audio alignment](http://cmusphinx.sourceforge.net/2014/07/long-audio-aligner-landed-in-trunk/) being developed in Sphinx

* <strike>`videogrep --input Short_clip.mp4 --transcribe` produces `Short_clip.mp4.transcription.txt`</strike>

* Manually transcribe to `Short_clip_manual_transcription.txt`

>  java -cp sphinx4-samples/target/sphinx4-samples-1.0-SNAPSHOT-jar-with-dependencies.jar edu.cmu.sphinx.demo.aligner.AlignerDemo Short_clip.wav Short_clip_manual_transcription.txt en-us-generic cmudict-5prealpha.dict cmudict-5prealpha.fst.ser