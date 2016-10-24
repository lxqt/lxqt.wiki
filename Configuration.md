## General

Global configuration files are stored in `/etc/xdg/lxqt/` whereas user-specific configuration is stored in `~/.config/lxqt/`, the *ini* format is
used.   

The main configuration files are

| LXQt component | configuration file |
|----------------|--------------------|
| lxqt-panel | panel.conf|
| lxqt-session | session.conf|
[to be continued...]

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

### Autostart Applications on Login

Launching applications at the beginning of LXQt sessions is implemented according to the to the XDG [Autostart Specification](https://www.freedesktop.org/wiki/Specifications/autostart-spec/).   

Basically this means suitable desktop entry files have to be placed in `~/.config/autostart/`.   
These files can be handled manually or from configuration dialogue [LXQt Session Settings](https://github.com/lxde/lxqt-session/blob/master/README.md#lxqt-session-settings) (binary `lxqt-config-session`) which belongs to [lxqt-session](https://github.com/lxde/lxqt-session).   

For an explanation of terms "Global Autostart" and "LXQt Autostart" see section [Autostart](https://github.com/lxde/lxqt-session/blob/master/README.md#autostart) in the repository's `README.md`.   
Note this distinction is currently suffering from a problem addressed in issue [lxqt#746](https://github.com/lxde/lxqt/issues/746).   

## Window managers

### General

LXQt does not provide its own window manager but any arbitrary window manager can be used, most notably Openbox, KWin, the window manager of KDE, and Xfwm4, the window manager of Xfce.   

The current window manager is stored in file `session.conf` as stated [above](Configuration#general) in section `[General]`
```
[General]
[...]
window_manager=xfwm4
[...]
```

It can be chosen in configuration dialogue [LXQt Session Settings](https://github.com/lxde/lxqt-session#lxqt-session-settings) of [lxqt-session](https://github.com/lxde/lxqt-session).

### Openbox

Configuration is handled by a configuration file [rc.xml](http://openbox.org/wiki/Help:Configuration), the user specific copy of which is normally in `~/.config/openbox/`.   
LXQt is using a specific copy of this file, see [LXQt specific configuration of window manager Openbox](https://github.com/lxde/lxqt-common#lxqt-specific-configuration-of-window-manager-openbox), and the project is maintaining a GUI [ObConf-Qt](https://github.com/lxde/obconf-qt) to edit this file.   

### KWin

The only GUI to configure KWin in LXQt sessions still is [System Settings](https://userbase.kde.org/System_Settings) of KDE. Unfortunately this represents a drawback of using KWin as a large part of KDE is needed to get this tool to work reasonably in LXQt sessions.   

### Xfwm4

Three tools are provided to configure this window manager.   
* Window Manager: Basic settings. Binary `xfwm4-settings`, desktop entry file `xfce-wm-settings.desktop`.
* Window Manager Tweaks: Additional / advanced settings. Binary `xfwm4-tweaks-settings`, desktop entry file `xfce-wmtweaks-settings.desktop`.
* Workspaces: Configures the virtual desktops. Binary `xfwm4-workspace-settings`, desktop entry file `xfce-workspaces-settings.desktop`.

All desktop entry files mentioned above have by default key `OnlyShowIn=XFCE;` and will thus not be visible in LXQt sessions including the panel's main menu. In order to use these desktop entry files in LXQt sessions remove this line either in the system copy of the files, normally in `/usr/share/applications/`, or in a user specific copy which has to be placed in `~/.local/share/applications/` most of the time.   

## Miscellaneous

### LibreOffice / OpenOffice vs. environment variable SAL_USE_VCLPLUGIN

Both office suites do not use one of the well-known widget toolkits like GTK or Qt but stick with their custom "Visual Component*s* Library (VCL)". Integrating with the former is handled by components called `plugins`.   

A choice among the available plugins is made by setting environment variable `SAL_USE_VCLPLUGIN` which is accepting values `gen` ("generic", hence no use of plugins / native VCL UI), `gtk` (GTK2), `gtk3` (GTK 3), kde (KDE3) and kde4 (KDE 4).   
System defaults are set by files `/etc/profile.d/libreoffice-<flavour>.<shell>`. In LXQt two more ways to tweak the variable exist:
* script `startlxqt`: This script which belongs to [lxqt-common](https://github.com/lxde/lxqt-common) and initiates LXQt sessions is setting `kde4` but *only* when no other value had been assigned by the scripts in `/etc/profile.d/` before.
* configuration dialogue [LXQt Session Settings](https://github.com/lxde/lxqt-session#lxqt-session-settings) allows for setting arbitrary environment variables and hence `SAL_USE_VCLPLUGIN` as well. By default it is not set this way but if set it supersedes both the other means to tweak the variable.

Note the support of the Qt ecosystem is rather poor. Unlike in GTK there's no interaction with the widget toolkit itself but with KDE libraries in an outdated version only. In particular it is currently not possible to use the generic Qt file chooser dialogues with LibreOffice or OpenOffice.   
Also, enabling a certain plugin does not necessarily mean the corresponding backends are available which rather have to be installed independently.   
