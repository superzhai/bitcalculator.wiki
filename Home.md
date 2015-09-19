# BitCalculator - a simple GUI HEX to BINARY converter for programmers #

BitCalculator is a simple tool that could help those who suffer hex/binary conversion while wrestling with driver development/hw registers stuff.



# Snapshot (Linux version running on Gnome) #
![linux_mainwindow.jpg](https://bitbucket.org/repo/AMXXLB/images/3246634348-linux_mainwindow.jpg)


# How to use #

BitCalculator is written by Qt for both Windows & Linux platform, below are snapshots for you to learning how to use it: 

To convert hex to binary, enter hex value into the **Hex field**, and press enter, it will convert hex to bit-wise value and show on the top half of the main window:

![windows7_hexedit.jpg](https://bitbucket.org/repo/AMXXLB/images/3916776153-windows7_hexedit.jpg)


# Partially manipulation of bit-wise value #

Use mouse to drag-select the bit-range:


Linux

![linux_drag_select.jpg](https://bitbucket.org/repo/AMXXLB/images/997171663-linux_drag_select.jpg)

Windows

![windows7_drag_select.jpg](https://bitbucket.org/repo/AMXXLB/images/3728603222-windows7_drag_select.jpg)



Then you could see there will be a popped up "Floating hex edit field" on the middle of dialog.

![windows7_floating_hexedit.jpg](https://bitbucket.org/repo/AMXXLB/images/1456813316-windows7_floating_hexedit.jpg)

You could now try to manipulate partially mask value via Floating Hex Edit Field.

Note that you could still select another range within 32 bits, just drag-select another rectangle to include the bit-range you want. And You could also click on each bit field to toggle/inverse the each bit.

# Linux Package Dependency

Debian-based distributions:
apt-get install libfontconfig1 libfreetype6 libx11-6 libxext6 libxfixes3 libxi6 libxrender1 libxcb1 libx11-xcb1 libxcb-glx0


# Tray icon notification #

Click tray icon on the notification area to hide/show the window, or right click, and select exit to quit the application. 

![linux_tray_icon.png](https://bitbucket.org/repo/AMXXLB/images/4145842370-linux_tray_icon.png)


# Download page #

[https://bitbucket.org/superzhai/bitcalculator/downloads](https://bitbucket.org/superzhai/bitcalculator/downloads)



