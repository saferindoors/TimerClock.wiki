# Welcome to the TimerClock wiki
Fell free to add / edit the documentation as you see fit.


# Basic usage

## Installation:
####Windows
Download the latest timerclock_vX.Y.Z_windows.zip from [releases](https://github.com/saferindoors/TimerClock/releases/) and extract the folder to any location, then run timerclock.exe.

#### MacOSX
1. Download and install NW.js from http://nwjs.io/ if you don't have it.
2. Download the latest timerclock_vX.Y.Z.nw from [releases](https://github.com/saferindoors/TimerClock/releases/).
3. Drag the timerclock_vX.Y.Z.nw onto NW.app.

Please note MacOSX has not been tested, but should run fine.


#### Linux
1. Download and install NW.js from http://nwjs.io/ if you don't have it.
2. Download the latest timerclock_vX.Y.Z.nw from [releases](https://github.com/saferindoors/TimerClock/releases/).
3. Run nw /path/to/timerclock_vX.Y.Z.nw

Linux tested on Ubuntu 15.04

## Modes:

####Count down/up to time
Enter a time or date to count to. Dates in the future will be counted down to, while dates in the past will be counted up to.

Formats supported:

* HH:MM - 24 hour time. EG: 13:25, 10:30 or 15:00.
* HH:MM:SS - 24 hour time with seconds. EG: 13:25:30, 10:30:10 or 15:00:33.
* h:MM am/pm - 12 hour time. EG: 10:00 AM or 1:53 pm.
* h:MM:SS am/pm - 12 hour time with seconds. EG: 10:00:33 AM or 1:53:10 pm.
* yyyy-mm-dd HH:MM:SS - Full date with 24 hour time. EG: 2014-02-15 13:00:00 or 2016-01-01 00:00:00.

#### Countdown timer
Counts down the specified amount of time.

Formats supported:

* MM - Minutes only. EG: 10 or 45.
* HH:MM - Hours and Minutes. EG: 1:45 or 3:00.
* HH:MM:SS - Hours, Minutes and Seconds. EG: 1:30:25, 0:10:30 or 4:00:10.

#### Stopwatch
Counts up, stopwatch style.

#### Big Clock
Displays the current time in the main part of the display.