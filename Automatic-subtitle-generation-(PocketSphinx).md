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