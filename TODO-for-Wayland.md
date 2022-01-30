The following features are still X11-only in our codebase:

Feature | Component | PoC/WIP/Pull request | Potentially useful tools/libraries
------- | --------- | ------------ |  --------- 
Activate NumLock keyboard modifier | lxqt-session | https://github.com/lxqt/lxqt-session/pull/368 | -
Set keyboard layout | lxqt-session/lxqt-config | https://github.com/lxqt/lxqt-session/pull/368 | -
Display keyboard layout | lxqt-panel's kbindicator | - | -
Window management (list, maximize/minimize, close,...) | lxqt-panel's taskbar | Patches for LXQt on Mutter - [Mutter](https://gitlab.gnome.org/Mark_4158/mutter/-/tree/kwindowsystem), [KWindowSystem](https://invent.kde.org/markx/kwindowsystem), [qtwayland](https://github.com/Mark-4158/qtwayland), [lxqt-panel](https://github.com/Mark-4158/lwqt-panel) | <ul><li>[damianatorrpm's wayfire-plugin_dbus_interface](https://github.com/damianatorrpm/wayfire-plugin_dbus_interface)</li><li>[dbusqt from DesQ project](https://gitlab.com/wayfireplugins/dbusqt)</li><li>[taskmaid, which exports wlr-foreign-toplevel via D-Bus](https://github.com/lilydjwg/taskmaid)</li></ul>
System tray | lxqt-panel's tray | - | -
Set cursor theme | lxqt-config-input | - | -
Global shortcuts | lxqt-globalkeys/qterminal (for drop-down terminals) | - | -
Take screenshots | lximage-qt/screengrab | - | [Screenshot protocol in xdg-desktop-portal](https://github.com/flatpak/xdg-desktop-portal/blob/master/data/org.freedesktop.portal.Screenshot.xml)
Absolute positions of windows | lxqt-panel/lxqt-notificationd | [Richard-Rogalski's config files for Sway](https://github.com/Richard-Rogalski/LXQt-and-Sway) give good hints | <ul><li>[wlr-layer-shell plugin from KDE](https://github.com/KDE/layer-shell-qt)</li><li>[wlrootsqt from DesQ project](https://gitlab.com/wlrootsqt/wlrootsqt)</li></ul>
Screen/display management | lxqt-config-monitor (via libkscreen) | - | [Disman](https://gitlab.com/kwinft/disman)