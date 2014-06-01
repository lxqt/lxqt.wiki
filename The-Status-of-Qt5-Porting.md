# Components with Qt5 support
* libfm: not needed
* liblxqt: yes (the XFitman part is X11 only)
* libqtxdg: yes
* lxmenu-data: not needed
* lxqt-about: yes
* lxqt-admin: yes
* lxqt-session: yes (the qt5 branch still need more testing)
* lxqt-common: not needed
* menu-cache: not needed
* pcmanfm-qt: yes
* lxqt-openssh-askpass: yes (the qt5 branch still need more testing)
* lxqt-policykit: yes (the qt5 branch still need more testing)

# Components without Qt5 support:
* liblxqt-mount: work in progress
* libsysstat: work in progress
* lxqt-appswitcher: no
* lximage-qt: no
* lxqt-config: no
* lxqt-config-randr: no
* lxqt-globalkeys: no
* lxqt-lightdm-greeter: no
* lxqt-notificationd: no
* lxqt-panel: work in progress (blocked by lxqt-globalkeys, libsysstat, and liblxqt-mount)
* lxqt-powermanagement: no
* lxqt-qtplugin: need to write a whole new Qt5 platform plugin
* lxqt-runner: no (blocked by lxqt-globalkeys)
* obconf-qt: no