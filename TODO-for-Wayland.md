The following features are still X11-only in our codebase:

Feature | Component | PoC/WIP/Pull request | Potentially useful tools/libraries
------- | --------- | ------------ |  --------- 
Activate NumLock keyboard modifier | lxqt-session | https://github.com/lxqt/lxqt-session/pull/368 | -
Set keyboard layout | lxqt-session/lxqt-config | https://github.com/lxqt/lxqt-session/pull/368 | -
Display keyboard layout | lxqt-panel's kbindicator | - | -
Window management (list, maximize/minimize, close,...) | lxqt-panel's taskbar | https://github.com/lxqt/lxqt-panel/pull/2007#issuecomment-1932774669| Patches for LXQt on Mutter - [Mutter](https://gitlab.gnome.org/Mark_4158/mutter/-/tree/kwindowsystem), [KWindowSystem](https://invent.kde.org/markx/kwindowsystem), [qtwayland](https://github.com/Mark-4158/qtwayland), [lxwt-panel](https://github.com/Mark-4158/lwqt-panel) <ul><li>[damianatorrpm's wayfire-plugin_dbus_interface](https://github.com/damianatorrpm/wayfire-plugin_dbus_interface) (Currently unmaintained)</li><li>[dbusqt from DesQ project](https://gitlab.com/wayfireplugins/dbusqt)</li><li>[taskmaid, which exports wlr-foreign-toplevel via D-Bus](https://github.com/lilydjwg/taskmaid)</li></ul>
System tray | lxqt-panel's tray | - | Is working
Set cursor theme | lxqt-config-input | - | (working in lxqt-config-appearance)
Global shortcuts | lxqt-globalkeys/qterminal (for drop-down terminals) | - | [org.freedesktop.portal.GlobalShortcuts](https://github.com/flatpak/xdg-desktop-portal/issues/624) protocol, supported by [KDE Plasma 5.27](https://invent.kde.org/plasma/xdg-desktop-portal-kde/-/merge_requests/80)
Take screenshots | lximage-qt/screengrab | - | <ul><li>[Screenshot protocol in xdg-desktop-portal](https://github.com/flatpak/xdg-desktop-portal/blob/master/data/org.freedesktop.portal.Screenshot.xml)</li><li>[grim](https://github.com/emersion/grim)</li><li>[slurp](https://github.com/emersion/slurp)</li><li>[Hyprshot](https://github.com/Gustash/Hyprshot)</li></ul>
Absolute positions of windows | lxqt-panel/lxqt-notificationd | [Richard-Rogalski's config files for Sway](https://github.com/Richard-Rogalski/LXQt-and-Sway) give good hints | <ul><li>[wlr-layer-shell plugin from KDE](https://github.com/KDE/layer-shell-qt)</li><li>[~~wlrootsqt from DesQ project~~](https://gitlab.com/wlrootsqt/wlrootsqt) (Deprecated)</li><li>[WayQt from Desktop Frameworks project](https://gitlab.com/desktop-frameworks/wayqt)</li></ul>
Screen/display management | lxqt-config-monitor (via libkscreen) |https://github.com/lxqt/lxqt-config/issues/916 | <ul><li>[wdisplay GUI](https://github.com/artizirk/wdisplays)</li><li>[kanshi](https://sr.ht/~emersion/kanshi/)</li></ul>|
colorpicker| panel-plugin | - |<ul><li>[hyprpicker](https://github.com/hyprwm/hyprpicker)</li></ul>

#### Wayland status overview

https://github.com/orgs/lxqt/projects/4/views/2

#### Results from testing already working components

Testing on labwc, wayfire, sway and hyprland.

**Note**: On wayfire using the [lxqt-desktop-shell](https://gitlab.com/wayfireplugins/lxqt-desktop-shell/-/tree/main) plugin pcmanfm-qt desktop, notifications, panel and runner main issues are fixed.

Labwc has added some good support for LXQt (window rules and actions) recently: desktop, top and left panel and runner working using [window rules](https://github.com/stefonarch/LXQt-Wayland-files/blob/7fbcd954630ac6860c432a9c90deb22d0519f337/lxqt-wayland/labwc/rc.xml#L68).

 Component | To fix | Issue/WIP/PR     | Notes 
-----------|--------|-----------|-----------
lxqt-panel      | position of the panel; Plugins not working: desktop switch, taskbar, kbindicator (is prevented from adding),show desktop, colorpicker     | - | Plugins working: sysstat, cpu monitor, network monitor, notifications, worldclock, main menu, wing menu, quicklaunch, mount, spacer, custom command, backlight, volume. 
lxqt-powermanagement| Button settings | - | -
lxqt-notificationd  | Position always center; steals focus |https://github.com/lxqt/lxqt-notificationd/pull/345 |Position and nofocus can be set with some compositors using window rules
lxqt-runner         | does not close on lost focus |https://github.com/lxqt/lxqt-runner/pull/273|-
PCManFM-Qt          | Desktop has to be in background | - | Working with window rules
QTerminal           | qterminal dropdown disappears when loosing focus | - | -
QTerminal           | dropdown windows have borders | https://github.com/lxqt/qterminal/pull/593 | A similar trick to https://github.com/lxqt/qterminal/pull/664 may be needed
lxqt-leave          | "Close session" doesn't close compositor and foreign processes; lockscreen does nothing |- |3 lockers are available atm: swaylock, waylock and gtklock;WIP [lxqt-wlogout](https://github.com/stefonarch/lxqt-wlogout)
lxqt-session        | different modules and autostart for X11 only/wayland only or both; integration with compositor; lock screen settings |  | Can be started in compositor's autostart settings 

