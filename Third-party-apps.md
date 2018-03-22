Once you've got LXQt running you may want to look for additional software complementing the desktop environment, in particular if you're new to LXQt, Qt desktop environments or even Linux altogether. So here's an overview what you may want to have a look at.   
More comprehensive lists of apps can e. g. be found in the wikis of Linux distributions [Arch Linux](https://wiki.archlinux.org/index.php/List_of_applications) or [Manjaro](https://wiki.manjaro.org/index.php?title=List_of_Qt_Applications).   

## Display managers

The display manager recommended to be used with LXQt is [SDDM](https://github.com/sddm/sddm) but any other display manager like GDM or LightDM is working, too.

## Complementary tools geared towards LXQt

A number of complementary tools exist providing features not included in the desktop environment itself (yet).   

### UI

#### lxqt-appswitcher

Alternate application (window) switcher meant to be more configurable and featureful than e. g. its counterpart provided by Openbox. https://github.com/zjes/lxqt-appswitcher

#### lxqt-qt5ct

Adjust Qt settings from LXQt sessions. https://gitlab.com/Zatherz/lxqt-qt5ct

### Networking

#### lxqt-connman-applet

Panel plugin (widget) to control [ConnMan](https://01.org/connman). https://github.com/surlykke/lxqt-connman-applet

#### nm-tray

Panel plugin (widget) to control [NetworkManager](https://wiki.gnome.org/Projects/NetworkManager), unlike its preexisting counterparts written in Qt. https://github.com/palinek/nm-tray

### Password storage

#### lxqt_wallet

Application meant to provide kwallet like functionality for LXQt. https://github.com/mhogomchungu/lxqt_wallet

## QtDesktop

The [QtDesktop](https://github.com/QtDesktop) project is an attempt to provide default applications needed in all desktop environments but written in Qt only.   

#### qps

A kind of GUI of binary `ps` and hence a tool to monitor running programs including a way to kill them should they freeze. https://github.com/QtDesktop/qps

#### screengrab

A powerful tool to take and upload screenshots. https://github.com/QtDesktop/screengrab

## Miscellaneous

#### Qlipper

Clipboard management. https://github.com/pvanek/qlipper

#### QDirStat

Qt-based directory statistics. KDirStat without any KDE. https://github.com/shundhammer/qdirstat

#### Qarma

A Qt utility for displaying dialog boxes from shell scripts or command line. https://github.com/luebking/qarma

#### qvkbd

A virtual keyboard written in Qt. https://github.com/KivApple/qvkbd
