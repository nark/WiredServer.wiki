### Generalities

It is always recommended to backup essential configuration files of your server before proceeding. Check the [[How to backup Wired Server]] for details.

## macOS

Since version 2.5-17, Wired Server for macOS supports auto-update using Sparkle. Go to `Menu > Wired Server > Check for Updates` to check if a new update is available. Download and relaunch `Wired Server.app` as asked, and everything is done for you.

### If you update manually

Wired Server updates on macOS operate automatically when you open a version of Wired Server.app that is different from the version already installed. If running, it will stop the server instance and replace the necessary files before restarting it.

## Linux

On Linux, you have to get the sources for the desired version then follow the standard [README file](https://github.com/nark/wired/blob/master/README.md) to configure and compile the `wired` binary. 

    ./configure ...
    make

NOTE: Do not proceed to `make install`.

Once done, the following files must be copied to your installation directory, as the following example:

    cp run/wired /usr/local/wired/wired
    cp run/wired.xml /usr/local/wired/wired.xml
    cp run/wiredctl /usr/local/wired/wiredctl

It is also recommended to look at the `run/etc/wired.conf` if any new settings has been added, you have to manually update your configuration file (`/usr/local/wired/etc/wired.conf`) with desired values.