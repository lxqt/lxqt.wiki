Release notes:

* libqtxdg
    * Has Qt5Svg as explicit dependency no [PR](https://github.com/lxde/libqtxdg/pull/100)
* lxqt-admin
    * No dependency on liboobs anymore [PR](https://github.com/lxde/lxqt-admin/pull/34#event-702974703)
* lxqt-common
    * Add xmessage as runtime dependency (for startlxqt) [PR](https://github.com/lxde/lxqt-common/pull/56#issuecomment-229433552)
* lxqt-panel
    * Search for apps and categories in the panel menu
    * Custom icon for menu widget
    * New "System theme" which follows your Qt style
    * Many performance improvements
    * Improved "Add new panel" dialog
    * Add option for locking panel
    * Autohide with animation
    * Proper layout for right-to-left locales
    * Show application's icon based on WM\_CLASS hint in taskbar (configurable)

* lxqt-config
    * Dependency on libxvb [commit](https://github.com/lxde/lxqt-config/commit/d268e8d4964a4676290a1d2a87826e5aa747ca72)
    * Dependency on libqtxdg [commit](https://github.com/lxde/lxqt-config/commit/304d5e55800c7a8d77585b739e6a36ec20b99102)
    
    
* pcmanfm-qt
    * Addressbar autocompletion
    * Possibility to hide menu bar
    * Better default layout in "detailed view"
    * Possibility to configure icon grid distances

* lxqt-runner
    * Browse history with up and down keys; history items sorted by relevance
    * Sort matching items by relevance
    * Option to show history items first
    * It now uses libmuparser instead of QtScript [PR](https://github.com/lxde/lxqt-runner/pull/45) _not merged yet_

* lxqt-session
      * Added separate configuration lxqt-rc.xml for openbox 
      * Option for screen locking before suspend/hibernate

* lxqt-qtplugin
      * Needs Qt5XdgIconLoader [commit](https://github.com/lxde/lxqt-qtplugin/commit/78735d5c38d2a1db221e1b3a71ec6c69ccf544e9)

* Translations have moved to a [separate repository](https://github.com/lxde/translations)

*....
