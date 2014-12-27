### Make a parsing script: `/usr/bin/gdocopen.sh`

* `cut -d\" -f 4` is the URL, just pass it to `google-chrome`
<pre>google-chrome $(cut -d\" -f 4 "$@")</pre>
* Make it executable: `chmod +x /usr/bin/gdocopen.sh`

### Make an application to call it:
* <small>`/usr/share/applications/gdocopen.desktop`</small>
<pre>
    [Desktop Entry]
    Name=gdocopen
    Exec=google-chrome $(cut -d\" -f 4 %U)
    Terminal=false
    Type=Application
    MimeType=application/vnd.google-apps.document;
</pre>

### Set as default

* First check `gdoc` doesn't have an associated mime-type: `grep 'gdoc' /etc/mime.types`
* Add it if not: `sudo vim /etc/mime.types` (as per [this](http://askubuntu.com/questions/179865/how-do-i-change-the-mime-type-for-a-file))
 <blockquote><pre>application/vnd.google-apps.document				gdoc</pre></blockquote>
* Set the `.desktop` file (and associated script) as default application for the new MimeType:
`xdg-mime default gdocopen.desktop "application/vnd.google-apps.document"`

### **If this doesn't change anything**

* Remove the line and from `/etc/mime.types` and [do it through XML](https://help.ubuntu.com/community/AddingMimeTypes#Another_way_to_add_a_MIME_Type)
* `sudo vim /usr/share/mime/application/vnd.google-apps.document.xml`
<blockquote>
<pre>
&lt;?xml version="1.0" encoding="utf-8"?>
&lt;mime-type xmlns="http://www.freedesktop.org/standards/shared-mime-info" type="application/vnd.google-apps.document">
  &lt;glob pattern="*.gdoc"/>
&lt;/mime-type>
</pre>
</blockquote>

* Update the system: `sudo update-mime-database /usr/share/mime`

:-1: :-1: :-1: :-1: :-1: :-1: :-1: :-1: :-1: :-1: :-1: **doesn't work!**

* `update-mime-database` deletes the xml file every time and variations on `Exec=` commands fail
* `file --mime-type -b ./GoogleDrive/University/{FILE}.gdoc` remains `text/plain`

### Retry application rather than MimeType

* `sudo ln -s /usr/bin/gdocopen.sh /usr/bin/gdocopen`

<pre>
#!/bin/bash

gdocurl=$(cut -d\" -f 4 "$@")
google-chrome "$gdocurl"
</pre>

* This works in the terminal, but fails when selected as default application in Nautilus
* Changing MimeType in the .desktop file associated with the Nautilus application to `text/plain` doesn't change Nautilus seeing it as an executable text file. Not being able to change the MimeType is preventing this being as simple as a double-click
* To open a `.gdoc` file you have to right click > Open with > gdocopen
* The default is applied to all text/plain mimetype files, not just the extension as hoped
* **Change the default program for a plain text file back to a text editor**. For some reason this makes Google Docs appear in the Open With dialogue for .gdoc files
![](http://i.imgur.com/CfXNbWI.jpg)