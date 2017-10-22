Even though some people often confuse LXQt as a *rewrite* of LXDE in Qt, this is not true.
PCMan, the original author of LXDE, started [experimenting with Qt](http://blog.lxde.org/?p=966), first by implementing a GUI for PCManFM in Qt. While doing so he wrote up [A Guide for Migrating from GTK+ to Qt](http://blog.lxde.org/?p=1000) where he sums up his experiences.

When he released a [preview](http://blog.lxde.org/?p=1013), some people feared that a Qt-based desktop environment would be too heavy and bloated, so he [posted about this](http://blog.lxde.org/?p=1026) too. LXDE was written in GTK+2, but times change and GTK+3 came out. Some people thought that GTK+3 was not good, and that a port to GTK+3 would have been rather bloated, but a Qt version wouldn't be.

Short notice: for those interested in numbers, PCMan later created another post about the usage and performance, which you can find [here](http://blog.lxde.org/?p=1117).

At the same time another group of people were working on a Qt-based desktop environment called razor-qt, and eventually the LXDE-Qt and razor-qt people [decided to work together](http://blog.lxde.org/?p=1046) and create *LXQt*. So instead of being a rewrite of LXDE in Qt, LXQt is rather a *lightweight* desktop environment heavily based on the razor-qt code base and a team consisting of LXDE and ex-razor-qt developers. This same information is stated in a post called [In memory of Razor-Qt](http://blog.lxde.org/?p=1312).

Some distributions still have it categorized under the name LXDE-Qt, for historical reasons that should be now clear. In [this post](http://blog.lxde.org/?p=1100) you can still see the name mentioned as *LXDE-Qt or LXQt*, but now the official name is settled, and it's **LXQt**

Initially it was developed in Qt4, in June 2014 it got [full Qt5 support](http://blog.lxde.org/?p=1134) and since version 0.9.0 only supports Qt5.

Recently it has been [switching](https://github.com/lxde/lxqt/wiki/KF5-usage-in-LXQt) from using many individually developed libraries to instead use the KFrameworks5 library. Again, some people where afraid of introducing *bloat* because they thought it would mean including all KDE libraries and dependencies, but once again this has not been the case. KFrameworks5 was actually introduced in an attempt to split the basic functionality from KDE specific libraries and thus make it usable in other projects then just KDE.
