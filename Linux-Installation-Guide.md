## Introduction
To install qView on a Linux computer as of now, you will have to build it from source (don't worry, it's easier than it sounds).

## Dependencies
Download qView by clicking the "Source code (tar.gz) or (zip)" button and subsequently extract it.

To build qView, you will need the following things basically:
* make
* g++
* qt5 5.9 or newer
* qmake if it's not included with qt
* qtsvg addon

Under Debian-based distros such as Ubuntu, that typically equates to the following packages:
* build-essential
* qt5-default
* libqt5svg5-dev

For the lazy: `sudo apt install build-essential qt5-default libqt5svg5-dev`

## Build
Navigate to the folder containing the .pro file and run 

`qmake && make && sudo make install`

If you ever want to uninstall qView, navigate to the same folder and run

`qmake && make && sudo make uninstall`

## Troubleshooting

#### When uninstalling, I see errors about failing to remove non-empty directories

This is actually perfectly normal, and is caused by the way qmake generates the Makefile. This should be ignored.


#### I see some errors while building along the lines of "nullptr was not declared", "only available with c++11", and "no member named 'setTabletTracking'".

Your Qt version is older than 5.9, the minimum version for qView.

#### The icon does not appear properly or multiple applications appear

This is caused by a linux-specific bug in qView 0.4 and is already fixed in 0.5 alphas

#### qmake: command not found

qmake is not in your "PATH" variable. That's okay, we can work around that.

Run `sudo find / -name 'qmake'` to find your qmake binary.

If you can't find anything, then you don't have qmake installed.
If you found qmake, it's now the simple matter of using it directly.


My Fedora 27 test machine houses qmake at `/usr/lib/qt5/qmake`, for example. We can use this in the command from above:


`/usr/lib/qt5/qmake && make && sudo make install`


Just replace the `/usr/lib/qt5/qmake` with the location of your qmake!