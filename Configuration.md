## General

Global configuration files are stored in `/etc/xdg/lxqt/` whereas user-specific configuration is stored in `~/.config/lxqt/`, the *ini* format is
used.   

The main configuration files are

| LXQt component | configuration file |
|----------------|--------------------|
| lxqt-panel | panel.conf|
| lxqt-session | session.conf|
[to be continued...]

## Window managers

LXQt uses Openbox as default window manager, but you are free to change that and e. g. use KWin, the window manager of KDE, or Xfwm4, the window manager of Xfce.   

The current window manager is stored in file `session.conf` as stated [above](Configuration#general) in section `[General]`
```
[General]
__userfile__=true
window_manager=xfwm4
```

It can be chosen in configuration dialogue [LXQt Session Settings](https://github.com/lxde/lxqt-session#lxqt-session-settings) of [lxqt-session](https://github.com/lxde/lxqt-session).

## Launching LXQt sessions

LXQt sessions are launched by a script `startlxqt` which belongs to [lxqt-common](https://github.com/lxde/lxqt-common), and handled by a binary ("session manager") `lxqt-session` which belongs to [lxqt-session](https://github.com/lxde/lxqt-session).   

### Launching from virtual terminals

In order to launch LXQt sessions from virtual terminals you have to write a line
```
exec startlxqt
```
in file `~/.xinitrc` (and make sure no other "exec" entry like this exists). The session can be launched by simply running `startx` in a virtual terminal's shell that way.   

### Launching by display managers

Display managers like [SDDM](https://github.com/sddm/sddm), the one recommended for LXQt, or LightDM are looking for available sessions in files `$XDG_DATA_DIRS/xsessions/*.desktop` where `$XDG_DATA_DIRS` is set to `/usr/share/` most of the times.   
LXQt is providing a file `lxqt.desktop` so its session should normally be detected and made available by display managers automatically, restarting the latter may be needed upon installing LXQt.   

Note if LXQt was installed in `/usr/local` file `lxqt.desktop` is stored in `/usr/local/share/xsessions` which is *not* considered by most display managers. So you'll either have to copy the file to `/usr/share/xsessions/` or create a symbolic link.   

## Autostart Applications on Login ##

Launching applications at the beginning of LXQt sessions is implemented according to the to the XDG [Autostart Specification](https://www.freedesktop.org/wiki/Specifications/autostart-spec/).   

Basically this means suitable desktop entry files have to be placed in `~/.config/autostart/`.   
These files can be handled manually or from configuration dialogue [LXQt Session Settings](https://github.com/lxde/lxqt-session/blob/master/README.md#lxqt-session-settings) (binary `lxqt-config-session`) which belongs to [lxqt-session](https://github.com/lxde/lxqt-session).   

For an explanation of terms "Global Autostart" and "LXQt Autostart" see section [Autostart](https://github.com/lxde/lxqt-session/blob/master/README.md#autostart) in the repository's `README.md`.   
Note this distinction is currently suffering from a problem addressed in issue [lxqt#746](https://github.com/lxde/lxqt/issues/746).   
