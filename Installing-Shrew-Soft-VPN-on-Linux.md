University of Manchester provides a Cisco VPN client that pretty much installs on Windows, but Linux requires a bit more work to get up and running.

Main ServiceDesk page: [How To:Install the Shrew Soft client on 64-bit linux](http://servicedesk.manchester.ac.uk/portal/app/portlets/results/viewsolution.jsp?solutionid=041025610164777)

> NB: (I advise) do not use the page "[How To: Install and use the VPN (Virtual Private Network) software on Linux](http://servicedesk.manchester.ac.uk/portal/app/portlets/results/viewsolution.jsp?solutionid=040924411541990)" - it suggests using the Cisco client and I've had trouble with it

As the ServiceDesk page suggests, install Shrew Soft by first downloading `ike` from [the shrew.net page](http://www.shrew.net/download/ike) (most recent **stable release**).

* Extract it -- simply right click and 'extract here' in the file viewer, or `tar -xzf ike*` on the command line (see README)
* enter the directory in a terminal (`cd ike`), and (as explained in the README) run a command to build the program: first though, this command has some important system requirements to sort out.


...these requirements can be installed through the `apt-get` package manager on Linux Mint/Ubuntu as follows:

* c++ compiler: `g++ --version` (version doesn't matter as long as it's installed, else `sudo apt-get install g++`)
   * it's also advisable to `sudo apt-get install build-essential` (generally important libraries)
* lex or flex (`lex --version` or `flex --version` - these should both be installed on Linux Mint, else `sudo apt-get install flex`)
* libedit (may very likely not be installed, so `sudo apt-get install libedit2 libedit-dev` - will not do anything if they are already installed)
* bison >= 2.3 (`bison --version` - should already be installed else `sudo apt-get install bison`)
* cmake >= 2.4 (`cmake --version` - may very likely not be installed, so `sudo apt-get install cmake`)
* openssl  >= 0.9.x (`openssl version` - should already be installed, else `sudo apt-get install openssl`)

Not listed in the README but also potential source of build problems:

* QT 4: one possible error message is "_Found unsuitable Qt version "" from NOTFOUND, this code requires Qt 4.x_". To avoid it: `sudo apt-get install libqt4-dev`

(This list is current as of October 2015, feel free to type `sudo apt-get install` and then the first few letters of a package name, then hit tab, to quickly list the available packages)

## Building

Again as specified in the README, for Linux:

```
cmake -DCMAKE_INSTALL_PREFIX=/usr -DQTGUI=YES -DETCDIR=/etc -DNATT=YES
```

If no errors appear (not including warnings, which should not prevent cmake successfully running), and you receive a message something like `Built target qikec`, run:

```
make
```

Which should not give a problem, and then:

```
make install
```

...`make install` may error out something like:

>  file INSTALL cannot copy file "/home/{USERNAME}/{DIRECTORY-PATH}/ike/source/iked/iked"
> to "/usr/sbin/iked"

This may well just require `sudo make install` instead. As the above error message states, the built `iked` program will be installed to the `/usr/sbin/iked` directory (unless a different parameter was passed to `cmake` earlier than `-DCMAKE_INSTALL_PREFIX=/usr`).

To check `ike` is now installed, run `iked`. If it is, you should receive a snarky error, "_you must be root to run this program !!!_" :smile: :+1: 

`iked` is the "daemon" that runs in the background, allowing a second program `qikea` to start, request credentials, and pass these to the university server using a VPN profile (see below).

* run `sudo iked` - the terminal will request your password
* run `ps cax | grep 'iked` - there should now be a process running called "iked".

## Optional - keyboard bindings to start the VPN

With this setup, each time you want to use VPN you have to open a terminal, type `sudo iked`, enter your password, run `qikea &` to make the VPN program run in the background (else closing the terminal window would end your session...) and it'd all be a bit awkward.

The easier way is to map keyboard bindings on Linux Mint to these 2 steps of VPN initiation. From the main menu (via the 'Windows button'), navigate to `Keyboard` > `Keyboard shortcuts` > `Custom shortcuts` > `Add new shortcut`, and add:

* "VPN step 1", command: `gnome-terminal -e "bash -c \"sudo iked;\"" --geometry 30x3 -t VPN` - this will open a small, 30-characters-wide-by-3-lines-tall, terminal window with a window title "VPN" and ask for your password then close itself (nice and 'user friendly' :relieved:) 
* "VPN step 2", command: `qikea`
* after you add these shortcuts you'll see "_Keyboard bindings: unassigned_" when one is selected in the shortcut list - double click _unassigned_ and the text will change to say "_Pick an accelerator_".  I use `Ctrl` + `Alt` + `V` for step 1, then `Windows key` + `Alt` + `V` for step 2, for pretty quick access to VPN.

## Using the VPN

Either by the keyboard shortcuts (`Ctrl` + `Alt` + `V` followed by `Windows key` + `Alt` + `V` after the popup terminal requests your password), or by terminal commands (`sudo iked` followed by `qikea &` and closing the terminal) you can now open the graphical program `qikea`. 

`qikea` needs a 'profile', the University of Manchester's is available (as of October 2015) at [woodstock.its.manchester.ac.uk/downloads/vpn/shrewsoft/Shrewsoft.vpn](http://woodstock.its.manchester.ac.uk/downloads/vpn/shrewsoft/Shrewsoft.vpn) (`File` > `Import` > select this downloaded file). It will then remember the configuration specified in this text file, and double clicking the profile's icon will give a popup requesting your username and password credentials (as used to login to my.manchester.ac.uk etc -- i.e. your short 'central username', not your email address.