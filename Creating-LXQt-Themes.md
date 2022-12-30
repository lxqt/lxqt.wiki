# Structure of an LXQt Theme
## Theme Stylesheets (*.qss)
Themes for LXQt consist of a named directory under `/usr/share/lxqt/themes/` (global) or `$HOME/.local/share/lxqt/themes/` (per-user). Inside these folders are:
* At least one Qt stylesheet, `lxqt-panel.qss`, even if completely blank; most also contain `lxqt-runner.qss` and `lxqt-notification.qss` to theme the `Alt + F2` dropdown and LXQt's desktop notifications.
* Resources used by the theme, such as SVG graphics. These are used to provide an icon for the main menu and, for example, customized arrows and other small graphical elements to give your theme a unique look. You may also provide a default wallpaper (see below).
* A `preview.png` image, 100px wide by 32px high. This is usually taken from the panel with the main menu and desktop switcher widgets in view, and provides a quick impression of what the theme looks like.
* Optionally, a `wallpaper.cfg` file which specifies the included desktop background, which the user may choose to apply or not from the theme switcher.
## Color Palettes
LXQt also supports user-specified palettes of 8 colors, which are applied to the base Qt widget style chosen from the theming preferences configurator. Palettes are stored under `/usr/share/lxqt/palettes/` (global) or `$HOME/.local/share/lxqt/palettes/` (per-user). These are standard plaintext files, and the 8 values are specified as HTML hex triplets (i.e., #RRGGBB). 

Keep in mind that some Qt widget styles are less amenable than others to picking up user-defined palette colors. In particular, Fusion and Plastik are rather well-behaved, while Oxygen enforces a shaded gradient and Kvantum will likely ignore them outright.

A sample palette file, that of the base Clearlooks theme, is shown below - note the `[Palette]` header before the actual color definitions:
> * `[Palette]`
> * `base_color=#ffffff`
> * `highlight_color=#80a0d0`
> * `highlighted_text_color=#ffffff`
> * `link_color=#0000ee`
> * `link_visited_color=#ffb3f7`
> * `text_color=#1a1a1a`
> * `window_color=#edeceb`
> * `window_text_color=#1a1a1a`

Most of these are self-explanatory. For the rest: `window_color` refers to the "bulk" of an application, such as a file manager's menubars and controls, while `base_color` would govern the display pane with the icon or list view of the filesystem in it; likewise the `text_color` and `window_text_color` definitions.

LXQt themes have the ability to pick up colors from the active palette, which allows for some interesting theming possibilities. For example, this is how Azuma Hazuki's <a href=https://github.com/AzumaHazuki/lxqt-themes-mint-y>Mint-Y LXQt themes collection</a> works: rather than ship nearly two dozen redundant full themes, it consists simply of a light and dark variant along with a set of palettes, from which the themes draw their highlights and accent colors. Switching palettes changes these colors dynamically.

# Writing Themes
## Qt Stylesheet Syntax
The syntax of .qss stylesheets should be immediately familiar to anyone who has worked with CSS, and is covered in great detail <a href=https://doc.qt.io/qt-6/stylesheet-reference.html>here</a>. Aspiring theme creators should be familiar with the <a href=https://doc.qt.io/qt-6/stylesheet-customizing.html#box-model>box model</a> and the <a href=https://doc.qt.io/qt-6/stylesheet-syntax.html>precedence rules</a> of QSS selectors.

As a quick refresher: QSS operates on an "outside-in" model, whereby more general selectors are overridden by more specific ones. The hypothetical case `* { color: #00ff00; background: #000000; } QMenu { color: #ffff00; background: #000040; }` will produce green text on a pure black background everywhere _except_ standard Qt menus, which will have yellow text on a navy-blue background.

## The LXQt Panel and its Plugins
While it is not mandatory to theme any specific widget or plugin inside any specific file, it is best practice to group them logically. As such, the majority of any given LXQt theme will likely exist in `lxqt-panel.qss`, which _is_ mandatory.

The LXQt panel consists of a base executable which draws a horizontal (or vertical) area onto the screen, optionally and by default reserving space for itself so as not to be covered by application windows. Everything we normally associate with a panel - application menu, taskbar, system tray, clock, and so forth - is a plugin, a small self-contained applet which is drawn in a specific position on the panel and which may be interacted with via mouse, keyboard, touch, etc.

LXQt includes many widgets derived from the base Qt classes, which are generally addressed with a `#` to denote that they are identifiers, rather than classes or class families of widgets; for example, `#MainMenu` references the "Start Menu" plugin of the LXQt panel, while `#MainMenu QMenu { some_option: something; }` will theme only those widgets of type QMenu that descend from (that is, which are created by and embedded in) the `#MainMenu` plugin itself.

# List of Addressable Widgets, Subcontrols, and Pseudostates
## The Panel
### `LXQtPanel #BackgroundWidget`
* This is the backdrop of the panel, what we see between plugins or in areas of empty space.
## The Main Menu
### `#MainMenu`
* This is the "start menu," which opens a standard FreeDesktop.org menu hierarchy when clicked. Has pseudostates `:pressed` and `:hover`.
### `#MainMenu QMenu`
* This will theme _all_ menus and submenus that are spawned as a result of a click on the area of the panel occupied by the plugin; if you wish to have separate settings specifically for the list of application categories, you may directly theme the `#TopLevelMainMenu` widget, in which case these settings will only apply to submenus.
### `#MainMenu QMenu::icon`
* Themes the space behind/around category and app icons, to the left of the name of the program or category. Has `:selected` pseudostate.
### `#MainMenu QMenu::item`
* Themes the names of categories/programs when not selected. Has `:selected` and `:disabled` pseudostates.
### `#MainMenu QLineEdit`
* This is the search bar, which allows you to filter and select applications easily by typing part or all of their names.
### `#MainMenu ActionView`
* This is the window that shows filtered results when using the search bar. Has subcontrol `::item`, which itself has pseudostates `:hover`, `:selected`, and `:selected:hover`.
### `#TopLevelMainMenu` 
* See above for how to use this selector. Can be useful for faking a Windows 9x/2000-style banner, as seen in <a href=https://github.com/pixelocdguy/windows-classic>PixelDocGuy's Windows Classic theme</a>.
* Has `::item` and `::separator` subcontrols.
## Menus and Submenus
### `QMenu`
* Notice there is no leading `#` here; theming QMenu will directly change the appearance of the base Qt widget class, which is used in its unaltered form for submenus and popups on the panel.
* Has subcontrols. Lots of them. 
* * `::item` (with pseudostates `:selected` and `:disabled`). 
* * `::left-arrow` and `::right-arrow` (with pseudostate `:selected`). 
* * `::indicator` (with lots of pseudostates - `:exclusive`, `:non-exclusive`, `:exclusive:checked`, `:non-exclusive:checked`, `:exclusive:checked:selective`, `:non-exclusive:checked:selected`, and possibly more. 
* Note that "exclusive" will act like a radio button and non-exclusive like a checkbox, and that these should _all_ be themed with `image: url(path/to/some/image.ext;)`. 
* **TODO: ADD ANY MISSING SUBCONTROLS/PSEUDOSTATES HERE** 
### `QMenu QToolButton`
* This one is a bit strange; theming it will actually alter menu and submenu _headers,_ which are implemented as vanilla QToolButtons.
## The Taskbar
### `#TaskBar`
* The backdrop of the taskbar.
### `#TaskBar QToolButton`
* The base state of a task in the taskbar, when it is not active, being hovered over, urgently asking for attention, etc. 
* Has pseudostates `:on` (active task), `:hover`, `:pressed`, `:on:hover`, and `[urgent="true"]` - note the lack of leading : on this one! 
## The Desktop Switcher
### `#DesktopSwitch`
* The backdrop of the virtual desktop tracker/switcher.
### `#DesktopSwitch QToolButton`
* The base state of a button representing a virtual desktop the user is _not_ currently viewing.
* Much like the taskbar's buttons, pseudostates `:on` (current desktop), `:hover`, `:pressed`, `:on:hover`, and `[urgent="true"]`.
* If you wish the desktop switcher to have the same appearance as the taskbar, you may specify `#TaskBar QToolButton, #DesktopSwitch QToolButton { ... setting: value; ... }` and their pseudostates to save effort and space.
## The Quicklauncher
### `#QuickLaunchPlaceHolder`
* Themes the "Drop application icons here" placeholder. Generally a `color` and `background` are enough here.
### `#QuickLaunch QToolButton`
* The individual icons for applications in the launcher. Has pseudostates `:hover` and `:pressed`.
## The Clock
### `#WorldClock (deprecates #Clock)`
* The backdrop of the clock plugin.
### `#WorldClockContent`
* The caption (time/date display) of the clock.
## The Status Notifier Area
### `#StatusNotifierPlugin (deprecates #Tray and #TrayIcon)`
* The backdrop of the system tray area. Note that LXQt now merges the older system tray widget into the status notifier; as such, there are no longer any themeable settings for it, but you must explicitly add the system tray widget after the status notifier in your panel.
### TODO: ADD MISSING WIDGETS AND THEIR SUBCONTROLS/PSEUDOSTATES. ANY AND ALL HELP IS APPRECIATED; PLEASE KEEP TO GENERAL STYLE ABOVE FOR READABILITY AND CONSISTENCY -- Hazuki 