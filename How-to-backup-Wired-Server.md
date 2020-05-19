Instead of giving you an exact procedure to backup Wired Server, this document will highlight the essential files and operations implied in the process.

## Wired Server for macOS

### Data files

`Wired Server.app` installs its data files (user accounts, boards, configuration, etc.) in the `~/Library/Wired` directory. 

Critical configuration files are listed below:

* `~/Library/Wired/banner.png`
* `~/Library/Wired/database.sqlite3`
* `~/Library/Wired/database.sqlite3.bak`
* `~/Library/Wired/etc/wired.conf`
* `~/Library/Wired/wired.log` (optional)

You are free to use any backup solution of your choice in order to make these files secure and restorable.

`Wired Server.app` also provides a graphical way of exporting/importing settings in `Menu > File > Import/Export Settings`. **WARNING:** The `Import Setting` feature is fixed only since Wired Server 2.5-19. `Export settings` in older version then 2.5-19 should work, even if it crash the app, the saved file should be importable in version equals or superior to 2.5-19.

NOTE: prefer doing your backups with the server off when possible.

## Linux

With a standard Linux installation, critical data files are located as below:

* `/usr/local/wired/banner.png`
* `/usr/local/wired/database.sqlite3`
* `/usr/local/wired/database.sqlite3.bak`
* `/usr/local/wired/etc/wired.conf`
* `/usr/local/wired/wired.log` (optional)

You are free to use any backup solution of your choice in order to make these files secure and restorable.