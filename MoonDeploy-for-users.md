## Introduction

![Downloading](https://github.com/giancosta86/moondeploy/blob/master/screenshots/downloading.png)


MoonDeploy is a *simple* and *open source* tool, written in Go, that:

* Starts any application having an associated **.moondeploy** file (called **app descriptor**)

* Transparently and consistently organizes (by website) such applications in a centralized, per-user directory - called *app gallery*: by default, such directory is **USER_DIRECTORY/MoonDeploy/apps**

* Automatically checks for updates and installs them

* Is especially suitable for open source applications hosted on [GitHub](https://github.com/)

There are already similar solutions (for example Java Web Start, Getdown or Zero Install), but MoonDeploy is designed to make both deployment and installation definitely minimalist and simple, as well as GitHub-aware.


## Requirements

MoonDeploy requires a **64-bit** system; actually, on Windows and Linux, MoonDeploy requires the *GTK runtime libraries* - but they are already provided by the Windows installer and are usually available on modern Linux distributions.


## Installation

MoonDeploy can be easily installed:

* **Windows** - Download *MoonDeploy-windows.exe* from the [download area](https://github.com/giancosta86/moondeploy/releases/latest) and run it: it will install MoonDeploy *for every user in the system*.

* **Linux** - Download *MoonDeploy-linux.zip* from the [download area](https://github.com/giancosta86/moondeploy/releases/latest), extract it and run the *setup.sh* script: it will install MoonDeploy *for the current user*

* **Mac OS X** - it is now supported, but the GUI is command-line only: you should download MoonDeploy's zip file from the [download area](https://github.com/giancosta86/moondeploy/releases/latest), extract it and manually associate MoonDeploy with *.moondeploy* files in your file manager.
If you are an experienced user, you might want to add the GTK+ user interface to your Mac OS version, too: please, consult [the build wiki page](https://github.com/giancosta86/moondeploy/wiki/Building-MoonDeploy).


## Installing an application

Most often, you'll employ MoonDeploy by consulting a web page in the browser and downloading a **.moondeploy** file - it is called *application descriptor*: MoonDeploy can open such files and then automatically downloads the related applications for you.

Once an application is installed, *on the first run*, by MoonDeploy, it is stored in a dedicated area called **app gallery** - one for each user in the system; its default path is **USER_DIRECTORY/MoonDeploy/apps**.

Every application is installed, within the app gallery, in a directory depending on its website: for example, apps downloaded from **GitHub** will be installed under the **github.com** subdirectory of the app gallery.


## Running an application

There are 3 ways to run an application:

* Double-click on its Desktop icon, provided you agreed to create it on first run

* Install [MaanBloem](http://gianlucacosta.info/MaanBloem), a visual, user-friendly application to easily run and manage your MoonDeploy applications. Start it (usually, via the Desktop shortcut), then select the app you wish to start and press the **Run app** button

* Find its **.moondeploy** descriptor in the dedicated directory of the app gallery, then open it with MoonDeploy - usually, by double-clicking on it, or by invoking **moondeploy DESCRIPTOR_FILE** on the command line.


## Uninstalling an application

Again, there are 2 simple ways:

* Start [MaanBloem](http://gianlucacosta.info/MaanBloem), then select the app you wish to delete and press **Uninstall**

* Alternatively, just delete its directory using its favorite file manager


## Logging

* Whenever an application is run, MoonDeploy stores a dedicated log within the logs directory. By default, it is **USER_DIRECTORY/MoonDeploy/logs**

* When the *logs* directory has reached a threshold (30 logs), it will be automatically emptied.


## Screenshots

![First-run prompt](https://github.com/giancosta86/moondeploy/blob/master/screenshots/firstRun.png)

![Downloading](https://github.com/giancosta86/moondeploy/blob/master/screenshots/downloading.png)

![Desktop shortcut](https://github.com/giancosta86/moondeploy/blob/master/screenshots/desktopShortcut.png)