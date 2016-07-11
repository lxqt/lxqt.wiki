This guide is for people who rather want to build LXQt from source instead of using the packages that their distribution provides.

Building LXQt is easy. This will show you how. Building LXQt from git is the best way to help the developers, testing the latest versions and patches and eventually contribution with code as well.

All LXQt components (except for libqtxdg) depend on Qt5 and no longer support Qt4. libqtxdg still supports Qt4, but by default links to Qt5. CMake >= 3.0.2 is required.

# Preparations
## Get Qt5 and other dependencies
To install LXQt from source, you need cmake and Qt5. For the individual components, there are listed further dependencies.

At the bottom of this page, we have listed the packages that you need to install for several distributions. Have a look there.

## Get the source code

```
$ git clone --recursive https://github.com/lxde/lxqt
$ cd lxqt
```

## Get Qt5
If your GNU/Linux distribution offers Qt5-packages, it could nevertheless be necessary to use the official Qt5 installer from the Qt-website. Some LXQt packages use private header files which are shipped with the official installer but some distributions do not include them, for example Ubuntu doesn't but openSUSE does.

*Note*: On openSUSE those packages are named like this: `libQt5Core-private-headers-devel libQt5Core-private-headers-devel` so it's **libQt5** system **private-headers-devel** .

### Using the Installer
To install Qt5, get the installer package from http://www.qt.io/download-open-source/, run it and install it at any location. Now you have to include the qmake binary in your path. Then, cmake can query the qmake binary for the location of the header-files and libs. An example on how to achieve this is by adding the following to your `~/.bashrc`:

```
export PATH=[path-to-Qt-bin]:$PATH
```

## The `build_all.sh` script

```
$ LXQT_PREFIX=/usr ./build_all.sh
```

If your distro is 64 bit and it installs libraries to lib64 rather than lib, try setting the LIB_SUFFIX environment variable to 64. The script is very simple, for development purposes, and may not work correctly. Building all of the components manually is safer at the moment.

## Enable debug build
Use the cmake switch `-DCMAKE_BUILD_TYPE=Debug` to enable a debug build.

## Using another compiler
To build with LLVM/Clang (the default compiler of FreeBSD), you need to tell CMake about it:

```
$ cmake -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang ..
```

Or you can do it globally:

```
$ export CC=clang
$ export CXX=clang++
```

# Installing the dependencies

## Debian
For any Debian version, first enable the experimental repos by adding them to /etc/apt/source.list. Then, copy paste this in terminal :

```
sudo apt-get -t experimental install libasound2-dev gtk-doc-tools libkf5guiaddons-dev libkf5windowsystem-dev libconfig-dev libdbusmenu-qt5-dev libexif-dev libkf5solid-dev libstatgrab-dev libudev-dev libsensors4-dev openbox-dev libpolkit-qt5-1-dev libpolkit-agent-1-dev libpulse-dev valac xcb libxcb-damage0-dev libxcb-dpms0-dev libxcb-screensaver0-dev libxcb-util0-dev
```

You can also get the latest qt5 (list to complete):

```
sudo apt-get -t experimental install qt5-default qt5-qmake
```

## Ubuntu
On Ubuntu, you can install everything you need from your package manager:

```
sudo apt-get install git cmake automake gtk-doc-tools valac # Build tools
sudo apt-get install qtbase5-dev qtbase5-private-dev libqt5x11extras5-dev qttools5-dev qttools5-dev-tools qtscript5-dev libpolkit-qt5-1-dev libqt5svg5-dev # Qt5
sudo apt-get install openbox openbox-dev # Openbox and Openbox development library. If you use another window manager, you do not need these.
sudo apt-get install libconfig-dev # For compton-conf. If you do not want to use compton, you probably don't want to install compton-conf, then you can omit this one.
sudo apt-get install libkf5windowsystem-dev libglib2.0-dev libstatgrab-dev libxkbcommon-x11-dev libkf5solid-dev libdbusmenu-qt5-dev libsensors4-dev libxcb-util0-dev libxcb-damage0-dev libxcomposite-dev libxrender-dev libasound2-dev libpulse-dev libpolkit-agent-1-dev libxcb-screensaver0-dev libxcb-dpms0-dev libexif-dev libkf5screen-dev libxcursor-dev # Libraries for the other components of LXQt
```

## openSUSE
On openSUSE you have to install the following development packages:

```
zypper in libQt5Widgets-devel libQt5DBus-devel libQt5Xml-devel libQt5Concurrent-devel libqt5-qtx11extras-devel libqt5-linguist-devel liblxqt-devel libqt5-qtbase-private-headers-devel kwindowsystem-devel libfm-devel
```

## Funtoo / Gentoo
On *ntoo you have to emerge:

```
emerge -a kwindowsystem kguiaddons liboobs polkit-qt qtsvg qtscript qtprintsupport libconfig
```

## General Hint
For each component of LXQt, you need a few external dependencies / libraries installed on your machine. Installed packages are checked by `cmake` itself or via `pkg-config`. `Cmake` finds packages by looking for a file called `PackagenameConfig.cmake`, `pkg-config` finds packages via a file called `packagename.pc`. If you are using another distribution and do not know which packages to install, you can search for these filenames.

# Building the base libraries

## libqtxdg

Provides freedesktop.org specs implementations for Qt.

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

### Qt4 support

For Qt4 support in libqtxdg, QtMimeTypes is required.

```
$ cd mimetypes
$ qmake
$ make
$ sudo make install
```

## liblxqt

Common base library for most LXQt components.

Additional dependencies: libqtxdg, KWindowSystem

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-globalkeys

Daemon and library for global keyboard shortcuts registration.

Additional dependencies: liblxqt, KWindowSystem

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-notificationd

Notification daemon and library.

Additional dependencies: liblxqt, KWindowSystem, Xlib

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## libsysstat

Library used to query system statistics (net status, system resource usage, etc.)

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## menu-cache

Dependencies: automake >= 1.9, pkg-config, libglib >= ?, gtk-doc, libfm-extra

* For menu-cache and libfm, we have a circular dependency: menu-cache depends on libfm-extra which is installed with libfm while libfm depends on menu-cache. To solve this issue, you can build and install libfm-extra only, see libfm-extra_only.

```
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
$ sudo ldconfig
```

## libfm-extra only

```
$ cd libfm
$ ./autogen.sh
$ ./configure --with-extra-only --sysconfdir=/etc
$ make
$ sudo make install
$ sudo ldconfig
```

## libfm

Dependencies: automake >= 1.9, intltool, gtk-doctools, pkg-config, glib >= 2.16, libexif (for thumbnails), menu-cache >= 0.5, valac >= 0.14 (optional, for actions support, only needs for build and has no runtime dep)

```
$ ./autogen.sh
$ ./configure --without-gtk --sysconfdir=/etc
$ make
$ sudo make install
$ sudo ldconfig
```

### Notices

* You may have to use --sysconfdir=/etc for some systems (such as Linux), otherwise config files will be installed to /usr/local/etc by GNU automake.
* The flag --without-gtk is also required here since we don't need to build libfm-gtk library.
* If you install menu-cache in /usr/local, do this prior to running configure `export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`.

### Special configure flags

* --enable-debug: add -g -O0, and other compiler flags required for debugging, disable optimization and generate debug symbols
* --enable-demo: also build a small demo program libfm-demo for testing libfm.

### Runtime dependencies

* gvfs (optional, trash can, remote filesystem mounting, and volume management requires gvfs)
* lxmenu-data (optional, required for menu://application to work, if you have gnome-menus package or other application menu definition files installed, this is not needed).

## libfm-qt

The Qt version of libfm.

Additional dependencies: libfm

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

# Build major components

## lxqt-panel

Desktop panel

Additional dependencies: libqtxdg, liblxqt, KWindowSystem, KGuiAddons, libkf5solid, lxqt-globalkeys, libsysstat, libdbusmenu-qt5
* Optional dependencies: libstatgrab (CPU Load Plugin and Network Monitor Plugin), libicu (Weather Plugin), alsa or pulseaudio (Volume Plugin), lm-sensors (Sensors Plugin), menu-cache, Xlib, xcb-util, xcb-damage (Xlib and xcb-* are for the xembed system tray)

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## pcmanfm-qt

File manager and desktop manager

Additional dependencies: libfm-qt, libfm >= 1.2, menu-cache >= 0.4, pkg-config, xcb
* If you install menu-cache or libfm in /usr/local, do this prior to running cmake: `export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
$ sudo ldconfig
```

Notice: PCManFM-Qt package also install a companion library, libfm-qt, which is the Qt binding of libfm.

## lxqt-session

Session manager

Additional dependencies: KWindowSystem, liblxqt, Xlib, libudev

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-runner

Applications launcher

Additional dependencies: liblxqt, KWindowSystem, lxqt-globalkeys, menu-cache

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-qtplugin

LXQt platform integration plugin for Qt5 (let all Qt programs apply LXQt settings)

Additional dependencies: liblxqt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-policykit

Policykit authentication agent

Additional dependencies: liblxqt, libqtxdg, polkit-qt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-powermanagement

Daemon use for power management and auto-suspend

Additional dependencies: xcb, x11-xcb, xcb-screensaver, xcb-dpms, libkf5solid, liblxqt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lximage-qt

Image viewer

Additional dependencies: pcmanfm-qt >= 1.2 (will be used for thumbnail generation and others), pkg-config, libexif

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-config

System configuration (control center)

Additional dependencies: KWindowSystem, Xlib, liblxqt, libqtxdg

Runtime dependencies: lxqt-qtplugin (changing the icon theme)

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## obconf-qt

Openbox configuration GUI

Additional dependencies: pkg-config, openbox development libs
* If you want to use Qt5, export USE_QT5=ON before you calling cmake. Make sure you do it in a clean build directory.

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## compton-conf
Compton configuration GUI

Additional dependencies: pkg-config, libconfig

Runtime dependency: compton (running with dbus support turned on)

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-about

About dialog for LXQt

Additional dependencies: liblxqt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

# Data files

## lxqt-common

Common data file required for running an LXQt session

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxmenu-data

Data files for application menu

Additional dependencies: automake >= 1.9

```
$ ./autogen.sh
$ ./configure --sysconfdir=/etc
$ make
$ sudo make install
```

Note: on some other distros, xdg config dir is not /etc/xdg, then pass appropriate --sysconfdir to the configure script according to the OS you use.

# Deprecated components

The following components were used in LXQt previously. They still work now, but they might not get future update.

## lxqt-config-randr

Simple monitor configuration (replaced by lxqt-config-monitor).

Additional dependencies: Xlib, Xrandr

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## liblxqt-mount

Library used to manage removable devices (replaced by Solid).

Additional dependencies: liblxqt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-openssh-askpass

Tool used with openssh to prompt the user for password (deprecated).

Additional dependencies: liblxqt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxinput-qt

Now, lxinput-qt is merged to lxqt-config.

## lxqt-appswitcher

Applications switcher

Additional dependencies: liblxqt, lxqt-globalkeys, libX11

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

## lxqt-lightdm-greeter

LXQt front-end for lightdm

Additional dependencies: liblxqt

```
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

* Configure: Open /etc/lightdm/lightdm.conf in an editor (with root privileges - eg. sudo vim /etc/lightdm/lightdm.conf) and make the 'greeter-session' line in the SeatDefaults section look like: `greeter-session=lxqt-lightdm-greeter`

After restarting lightdm the greeter should show up.
