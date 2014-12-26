Google Drive now downloads `.gdoc` extension Docs files as docx. This is pretty useless as the conversion doesn't work very well, and there should really be an option to turn this off - as for the optional conversion of uploaded documents.

## Workaround using gdrive command-line interface

* [Install gdrive cli](https://github.com/prasmussen/gdrive)
  * Requires Go (`sudo apt-get install gccgo-go`)
  * Save the appropriate binary from the [Downloads subsection](https://github.com/prasmussen/gdrive#downloads) in `/usr/local/bin/`
  * Add it to your path in `.bashrc` with e.g. `export PATH=$PATH:/usr/local/bin/drive-linux-amd64` for Intel 64-bit architecture
  * Make it executable with e.g. `sudo chmod +x /usr/local/bin/drive-linux-amd64`
  * You now have to run `drive-linux-amd64`, which provides a URL. Open it and enter verification code ([OAuth2](http://oauth.net/2/))
  * Symlink it: `sudo ln -s /usr/local/bin/drive-linux-amd64 /usr/local/bin/drive`
  * `drive` should now be a functional terminal command
* 