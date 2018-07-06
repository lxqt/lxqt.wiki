## Overview

As of May 2018 the LXQt project uses a own [Weblate instance](https://weblate.lxqt.org) for translations except desktop files. We are working on a solution that include desktop files too. Potential translators should chose Weblate as the preferred translation tools, local translations with QtLinguist are still possible but not recommended.

## General approach

Just open https://weblate.lxqt.org and you are ready to go - one can create an account or use an existing github account for login. ( ... the read the docs should appear here - but the docs still need to be written ... )

### Desktop entry files

As mentioned above these are still comprised in distinct components' repositories like the one of [PCManFM-Qt](https://github.com/lxqt/pcmanfm-qt) where they reside in a folder `translations`. Translations are handled by snippets like `pcmanfm-qt_de.desktop` comprising nothing but the respective translation.
The most reasonable way to edit desktop entry files is just an arbitrary text editor.

### Translations available in Weblate

- [compton-conf](https://weblate.lxqt.org/projects/lxqt/compton-conf) promo
- [libfm-qt](https://weblate.lxqt.org/projects/lxqt/libfm-qt/) promo
- [liblxqt](https://weblate.lxqt.org/projects/lxqt/liblxqt/) promo
- [lximage-qt](https://weblate.lxqt.org/projects/lxqt/lximage-qt/) promo
- [lxqt-about](https://weblate.lxqt.org/projects/lxqt/lxqt-about/) promo
- **lxqt-admin** 
  - [lxqt-admin-time](https://weblate.lxqt.org/projects/lxqt/lxqt-admin-time/)
  - [lxqt-admin-user](https://weblate.lxqt.org/projects/lxqt/lxqt-admin-user/)
- [lxqt-archiver](https://weblate.lxqt.org/projects/lxqt/lxqt-archiver/) promo
- **lxqt-config** promo
  - [liblxqt-config-cursor](https://weblate.lxqt.org/projects/lxqt/lxqt-config-cursor/)
  - [lxqt-config](https://weblate.lxqt.org/projects/lxqt/lxqt-config/)
  - [lxqt-config-appearance](https://weblate.lxqt.org/projects/lxqt/lxqt-config-appearance/)
  - [lxqt-config-brightness ](https://weblate.lxqt.org/projects/lxqt/lxqt-config-brightness/)
  - [lxqt-config-file-associations](https://weblate.lxqt.org/projects/lxqt/lxqt-config-file-associations/)
  - [lxqt-config-input](https://weblate.lxqt.org/projects/lxqt/lxqt-config-input/)
  - [lxqt-config-locale](https://weblate.lxqt.org/projects/lxqt/lxqt-config-locale/)
  - [lxqt-config-monitor](https://weblate.lxqt.org/projects/lxqt/lxqt-config-monitor/)
- [lxqt-globalkeys](https://weblate.lxqt.org/projects/lxqt/lxqt-globalkeys-config/) promo
- **lxqt-notificationd**
  - [lxqt-config-notificationd](https://weblate.lxqt.org/projects/lxqt/lxqt-config-notificationd/)
  - [lxqt-notificationd](https://weblate.lxqt.org/projects/lxqt/lxqt-notificationd/)
- [lxqt-openssh-askpass](https://weblate.lxqt.org/projects/lxqt/lxqt-openssh-askpass/) promo
- **lxqt-panel**
  - [panel](https://weblate.lxqt.org/projects/lxqt/lxqt-panel/)
  - [plugin-colorpicker](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-colorpicker/)
  - [plugin-cpuload](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-cpuload/)
  - [plugin-desktopswitch](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-desktopswitch/)
  - [plugin-directorymenu](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-directorymenu/)
  - [plugin-dom](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-dom)
  - [plugin-kbindicator](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-kbindicator/)
  - [plugin-mainmenu](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-mainmenu/)
  - [plugin-mount](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-mount/)
  - [plugin-networkmonitor](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-networkmonitor/)
  - [plugin-quicklaunch](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-quicklaunch/)
  - [plugin-sensors](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-sensors/)
  - [plugin-showdesktop](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-showdesktop/)
  - [plugin-spacer](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-spacer/)
  - [plugin-statusnotifier](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-statusnotifier/)
  - [plugin-sysstat](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-sysstat/)
  - [plugin-taskbar](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-taskbar/)
  - [plugin-tray](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-tray/)
  - [plugin-volume](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-volume/)
  - [plugin-worldclock](https://weblate.lxqt.org/projects/lxqt/lxqt-panel-plugin-worldclock/)
- [lxqt-policykit](https://weblate.lxqt.org/projects/lxqt/lxqt-policykit-agent/) promo
- **lxqt-powermanagement**
  - [lxqt-config-powermanagement](https://weblate.lxqt.org/projects/lxqt/lxqt-config-powermanagement/)
  - [lxqt-powermanagement](https://weblate.lxqt.org/projects/lxqt/lxqt-powermanagement/)
- [lxqt-runner](https://weblate.lxqt.org/projects/lxqt/lxqt-runner/) promo
- **lxqt-session**
  - [lxqt-config-session](https://weblate.lxqt.org/projects/lxqt/lxqt-config-session/)
  - [lxqt-leave](https://weblate.lxqt.org/projects/lxqt/lxqt-leave/)
  - [lxqt-session](https://weblate.lxqt.org/projects/lxqt/lxqt-session/)
- [lxqt-sudo](https://weblate.lxqt.org/projects/lxqt-/lxqt-sudo/) promo
- [obconf-qt](https://weblate.lxqt.org/projects/lxqt/obconf-qt/) promo
- [pavucontrol-qt](https://weblate.lxqt.org/projects/lxqt/pavucontrol-qt/) promo
- [pcmanfm-qt](https://weblate.lxqt.org/projects/lxqt/pcmanfm-qt/) promo
- [qps](https://weblate.lxqt.org/projects/lxqt/qps/) promo 
- [qterminal](https://weblate.lxqt.org/projects/lxqt/qterminal/) promo
- [qtermwidget](https://weblate.lxqt.org/projects/lxqt/qtermwidget/) promo
- [screengrab](https://weblate.lxqt.org/projects/lxqt/screengrab/) promo