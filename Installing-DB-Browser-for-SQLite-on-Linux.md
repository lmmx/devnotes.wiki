- the guidance [notes](http://sqlitebrowser.org/) just say "works well on Linux", it's not too hard to find build instructions but...
- there's also a ppa:

```sh
sudo add-apt-repository -y ppa:linuxgndu/sqlitebrowser
sudo apt-get update
sudo apt-get install sqlitebrowser
```

- no fuss !

- in future, may have to change "if Launchpad decides to discontinue building" - see [building.md](https://github.com/sqlitebrowser/sqlitebrowser/blob/master/BUILDING.md)

## see also

- http://dev.prodigi.us/post/python-how-to-work-with-sqlite3/
- http://sebastianraschka.com/Articles/2014_sqlite_in_python_tutorial.html