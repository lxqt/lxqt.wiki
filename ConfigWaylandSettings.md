## LXQt Wayland Session

## General

For an overall Wayland support, LXQt 2.1.x or -git is required, while most components already support Wayland in V2.0.x.

[lxqt-wayland-session](https://github.com/lxqt/lxqt-wayland-session) has to be installed for enabling "Wayland Settings" in "Session Settings". The panel can choose a specific backend for each compositor to enable workspace switcher, other workspace related menu-items, and more. At the moment the available backends are X11 (xcb), a general one for wlroots-based compositors, and another for kwin_wayland.

#### Disabled Components

Some components cannot be used under Wayland, and an information dialog will be shown if they are launched there. This includes "Keyboard and Mouse", "Shortcut Keys", power key settings in "Power Management", and "Monitor Settings" which works only under kwin_wayland. Those settings are handled directly by the compositor now and can be configured in its settings. Some panel widgets are not supported at all (Keyboard State) or not on every compositor (Desktop Switcher, Show Desktop), depending on whether there is a dedicated backend available or not. Some right click menu-items of task-bar buttons are grayed out if unavailable.

Note that also ScreenGrab does not support Wayland either.

#### Compositors

The compositor can be chosen in the settings. The supported stacking compositors are labwc, Wayfire and kwin_wayland, while the tiling ones are Hyprland, river and Sway. For a working taskbar the compositor should support `wlr-foreign-toplevel-management-unstable-v1` protocol; for starting an LXQt session under them, the command `lxqt-session && <logout_command>` has to be added in the autostart setting of the compositor.

For the supported compositors, minimal default settings based on their default settings are shipped and will be installed in `~/.config/lxqt/wayland/` folder at the first start, except for `kwin_wayland` and labwc, where the default configurations are used. A GUI configuration tool is available for labwc (labwc-tweaks) and Wayfire (wcm).


| Features          | Hyprland | labwc    | Kwin_wayland | River  | Sway   | Wayfire  | Niri |
|-------------------|:---------|:---------|:-------------|:-------|:-------|:---------|-------|
| Type              | Tiling   | Stacking | Stacking     | Tiling | Tiling | Stacking | Tiling |
| Gui Configuration |       -  | partial  | yes          |     -  |    -   | yes      | - |
| Animations/Effects| yes      | Shadows only | yes      |     -  |    -   | yes      | yes |
| Titlebar Menu     | -        | Custom   |  Default     | -      | -      | -        | No |
| Config File Format| custom   | xml      | ini          | script | custom | ini      | kdl |
| Screen Magnifier  | yes      | yes      | yes          |     -  |  -     | yes      |  No |
| Notes             |          |          |Kwin has its own lock settings consider disabling it.|Taskbar cannot activate windows on other tags.|        |     |   |   |

Consider disabling the shortcut for exiting the compositor to avoid accidental killing of the session.

#### Screen Lockers

Supported/tested screenlockers are `swaylock`, `waylock` and `hyprlock`. On kwin_wayland `loginctl lock-session` has to be set in the mask. Other Wayland screenlockers may work as well.

#### Global Shortcuts

Shortcuts are handled exclusively by the compositor. Because of that, applications launched by such shortcuts may not exit decently on logging out if they are running before the session ends. That might result in unsaved settings on logging out. The reason is that their processes are not controlled by LXQt Session.

As a workaround, you could use shortcuts that launch applications through pcmanfm-qt, which will make them exit gracefully when the session ends. Example for Hyprland:

Instead of `exec = featherpad` use `exec = pcmanfm-qt '/usr/share/applications/featherpad.desktop'`.
The corresponding `.desktop` file has to be marked as "Trusted" in `/usr/share/applications` to avoid the dialog window popping up.

#### Global Scaling

Global scaling in "LXQt Session Settings" is not working overall perfectly atm. Best results can be achieved in the settings of the compositor if supported, as Wayland supports per-monitor scaling. 
Examples:

Hyprland: `monitor=,preferred,auto,1.2`

Sway: `Output eDP-1 scale 1.2`

For all compositors supporting `wlr-output-management protocol` [kanshi](https://sr.ht/~emersion/kanshi/) can be configured. For kwin_wayland  KDE's `systemsettings` can be used.

####  Brightness, Volume, Multimedia Keys (XF86-*)

Please check your compositor configuration if some of them aren't working. Sway, for example, uses `pactl` (part of libpulse) for volume, while labwc and Wayfire use `pamixer` by default, which may not be present in your installation.

#### Third party tools (mostly for wlroots aka NOT usable under kwin_wayland)

* `swayidle` Screen blanking/monitor off in combination with `wlopm`
* `swaybg` Background below desktop (splash)
* `lswt` list Wayland toplevels (windows), useful for window rules
* `wlrctl` Command line utility for miscellaneous wlroots extensions
* `wlopm` Turn off monitor(s)
* `wtype` Sending keystrokes (p.e. in custom command plugin or shortcuts)
* `kanshi` Monitor settings
* `wdisplay` Monitor settings on the fly
* `copyQ` Clipboard manager, needed as on Wayland clipboard content is lost when the app is closed.
* `wvkbd` Virtual keyboard
* `wev` List keypress and mouse events
* `grim` and `slurp` Screenshot
* `wf-recorder ` Screencast
* `wshot` GUI for screenshots

#### Issues, Tips and Tricks

##### Tooltips and popups (Qt bugs)

* Hovering fast over items tooltips won't change position.
* On bottom and right panels some tooltips and some popups align to screen border.

See https://github.com/lxqt/lxqt-panel/issues/2092 for status.

##### Generic Icons in Taskbar

Check "Use icons by window class" in taskbar settings.

##### Desktop icons under the panel

PCManFM-Qt's desktop cannot now about the panels. Set needed margin(s) in "Desktop Preferences",



##### 3-finger-swipe to switch workspace also in other compositors as kwin and Hyprland.

`~/.config/libinput-gestures.conf :

```
# Add this to auto-start in compositor: libinput-gestures-setup start
# https://github.com/bulletmark/libinput-gestures

# sway
gesture: swipe left 3   swaymsg -t command workspace next_on_output
gesture: swipe right 3  swaymsg -t command workspace prev_on_output

# labwc (with C-A-right configured in rc.xml)
gesture: swipe left 3   wtype  -M ctrl -M alt -P right
gesture: swipe right 3 wtype  -M ctrl -M alt -P left

```

##### Screenshot shortcuts examples with grim/slurp

Save to executable files `screenshot_full` and `screenshot_area and set shortcuts like Alt+Print/Ctrl+Print.
```
grim /tmp/screen_full_$(date +'%a_%T_.png') &&
 notify-send -a grim -i screengrab -t 2000 "Full screenshot saved"
lximage-qt /tmp/screen_full_$(date +'%a_%T_.png')
```
```
grim -g "$(slurp -d)" - | wl-copy -t image/png && notify-send -a grim -i screengrab -t 2000 "Screenshot saved to clipboard"
```

##### Action icons in the panel

Custom command plugin can trigger actions for which shortcuts are configured, using `wtype`. Example: Go to workspace right|left.

##### Display keyboard layout in panel (2 layouts only)

Add to XKB_DEFAULT_OPTIONS: `grp_led:scroll`, example labwc:
`XKB_DEFAULT_OPTIONS=grp:caps_toggle,grp_led:scroll`

Add `if [ "$(cat /sys/class/leds/input3\:\:scrolllock/brightness)" == "1" ]; then echo "US";else echo "DE"; fi` as command. Repeat every second. `/sys/class/leds/input3` can be different on different OS.

#### Running SDDM under Wayland

`/etc/sddm.conf`
```
[General]
...
DisplayServer=wayland


[Wayland]
...
SessionLogFile=/tmp/wayland-session.log
CompositorCommand=labwc
```

SDDM uses `/var/lib/sddm/` as home directory where the compositor should be configured, otherwise default settings will be applied:

`/var/lib/sddm/.config/labwc/rc.xml`
```
<?xml version="1.0"?>
<labwc_config>

<keyboard>
    <keybind key="A-Space">
      <action name="ShowMenu" menu="client-menu" />
    </keybind>
    <keybind key="A-k">
      <action name="Execute">
        <command>wvkbd-mobintl</command>
      </action>
    </keybind>
</keyboard>

  <mouse>
    <default />
  </mouse>
  <libinput>
    <device category="default">
      <naturalScroll>no</naturalScroll>
      <pointerSpeed>0.8</pointerSpeed>
      <accelProfile>adaptive</accelProfile>
      <tap>yes</tap>
      <disableWhileTyping>yes</disableWhileTyping>
    </device>
  </libinput>
</labwc_config>



