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
To edit or add applications you'd like to start once you've logged in to your LXQt session, click the LXQt panel -> Preferences -> LXQt Settings -> Session Settings. From this window, click on "AutoStart" on the right side. Here you can add a new application to either the global autostart (to apply to every login) or your local autostart (labled LXQt Autostart). 
