### /usr/share/applications/gdocopen.desktop

    [Desktop Entry]
    Name=gdocopen
    Exec=/usr/bin/gdocopen.sh %U
    Terminal=false
    Type=Application
    MimeType=text/plain;

### Set as default

* First check `gdoc` doesn't have an associated mime-type: `grep 'gdoc' /etc/mime.types`
* Add it if not: `sudo vim /etc/mime.types` (as per [this](http://askubuntu.com/questions/179865/how-do-i-change-the-mime-type-for-a-file))
  * <pre>application/vnd.google-apps.document				gdoc</pre>
  * 
``