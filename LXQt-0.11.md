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
    * Option not ovveride wallpaper when changing theme
    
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

* lxqt-runner
      * support for system/notheme by filling background [commit](https://github.com/lxde/lxqt-runner/commit/a321db560e23bb1f54dc8b3e7be622193899a688)
      * use default icons for down and close [commit](https://github.com/lxde/lxqt-runner/commit/d9df07aaf52d121478f1577fd09034074308731c)
      * have one instance [commit](https://github.com/lxde/lxqt-runner/commit/b4982585c68ed85b1b9f82d85456952c11123c07)
      * sort history by relevance [commit](https://github.com/lxde/lxqt-runner/commit/95c1024ea3c3688666b9971e5054cd02edd7f887)
      * fix hiding of runner when it looses focus [commit](https://github.com/lxde/lxqt-runner/commit/95f335b21db44c61ecbd17d900c0b69a432133b3)

* Translations have moved to a [separate repository](https://github.com/lxde/translations)

*....
