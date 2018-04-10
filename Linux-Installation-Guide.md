## Introduction
To install qView on a Linux computer as of now, you will have to build it from source (don't worry, it's easier than it sounds).

## Dependencies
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

This is actually normal, and is no cause for concern.


#### I see some errors while building along the lines of "nullptr was not declared", "only available with c++11", and "no member named 'setTabletTracking'".

Your Qt version is older than 5.9, the minimum version for qView.

#### The icon does not appear properly

This is caused by a bug in qView 0.4 and is fixed in 0.5