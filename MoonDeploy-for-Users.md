## Introduction

![Downloading](https://github.com/giancosta86/moondeploy/blob/master/screenshots/downloading.png)


MoonDeploy is a simple and open source tool, written in Go, that:

* Starts any application having an associated **.moondeploy** descriptor

* Transparently and consistently organizes (by website) such applications in a centralized, per-user directory - called *app gallery*: by default, such directory is **USER_DIRECTORY/MoonDeploy/apps**

* Automatically checks for updates and installs them

* Is especially suitable for open source applications hosted on [GitHub](https://github.com/)

There are already similar solutions (for example Java Web Start, Getdown or Zero Install), but MoonDeploy is designed to make both deployment and installation definitely minimalist and simple, as well as GitHub-aware.


## Requirements

MoonDeploy requires a **64-bit** system. In particular, to correctly start applications from your web browser, it is recommended that you use the *64-bit version of your favorite browser*, which should be free to download from the browser's website.

Actually, on Windows and Linux, MoonDeploy requires the *GTK runtime libraries* - but they are already provided by the Windows installer and are usually available on modern Linux distributions.


## Installation

MoonDeploy can be easily installed:

* **Windows** - Download *MoonDeploy-windows.exe* from the [download area](https://github.com/giancosta86/moondeploy/releases/latest) and run it: it will install MoonDeploy *for every user in the system*.

* **Linux** - Download *MoonDeploy-linux.zip* from the [download area](https://github.com/giancosta86/moondeploy/releases/latest), extract it and run the *setup.sh* script: it will install MoonDeploy *for the current user*

* **Mac OS X** - it is now supported, but the GUI is command-line only: you should download MoonDeploy's zip file from the [download area](https://github.com/giancosta86/moondeploy/releases/latest), extract it and manually associate MoonDeploy with *.moondeploy* files in your file manager.
If you are an experienced user, you might want to add the GTK+ user interface to your Mac OS version, too: please, consult [the build wiki page](https://github.com/giancosta86/moondeploy/wiki/Building-MoonDeploy).


## Running an application




* While consulting a web page in the browser, download a **.moondeploy** file and open it with MoonDeploy - for example, by double-clicking it

* By default, the app gallery, which contains all the installed apps, is **USER_DIRECTORY/MoonDeploy/apps**

* Whenever an application is run, MoonDeploy stores a dedicated log within the logs directory. By default, it is **USER_DIRECTORY/MoonDeploy/logs**

* To uninstall an application, just remove its directory from the app gallery using your file manager