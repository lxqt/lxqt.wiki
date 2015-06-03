Global configuration files are stored in `/etc/xdg/lxqt/` where as user
specific configuration is stored in `~/.config/lxqt/`, the *ini* format is
used.

# lxqt-session #

File: session.conf

## Change window manager ##
LXQt uses Openbox as default window manager, but you are free to change that.
One popular choice ice xfwm4, the window manager of XFCE.

```
[General]
__userfile__=true
window_manager=xfwm4
```
