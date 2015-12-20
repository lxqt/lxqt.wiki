Global configuration files are stored in `/etc/xdg/lxqt/` whereas user-specific configuration is stored in `~/.config/lxqt/`, the *ini* format is
used.

# lxqt-session #

File: session.conf

## Change window manager ##
LXQt uses Openbox as default window manager, but you are free to change that.
One popular choice is xfwm4, the window manager of Xfce.

```
[General]
__userfile__=true
window_manager=xfwm4
```

## Autostart Applications on Login ##
To have X applications start on login, click the main menu from the LXQt -> Preferences -> LXQt Settings -> Session Settings. Alternatively, this can be launched with:
```
lxqt-config-session
```
From this window, click on "Autostart" on the left side. Here you can add a new application to either the global autostart (launched in all sessions implementing the said specification) or your local autostart (labeled LXQt Autostart) (See [issue 746](https://github.com/lxde/lxqt/issues/746) for a bug related to this option). 
