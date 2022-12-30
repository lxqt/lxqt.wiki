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

LXQt includes many widgets derived from the base Qt classes, which are generally addressed with a `#` to denote that they are identifiers, rather than classes or class families of widgets; for example, `#MainMenu` references the "Start Menu" plugin of the LXQt panel, while `#MainMenu QMenu { some_option: something; }` will theme only those widgets of type QMenu that descend from (that is, which are created by and embedded in) the `#MainMenu` plugin itself. 