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

# Components without Qt5 support:
* lxqt-policykit: partial (can be compiled, but libpolkit-agent-qt does not support qt5, so it's not working. Maybe we need to use libpolkit-agent directly.)
* liblxqt-mount: work in progress
* libsysstat: work in progress
* lxqt-globalkeys: no
* lxqt-notificationd: no
* lxqt-powermanagement: no
* lxqt-runner: no (blocked by lxqt-globalkeys)
* lxqt-panel: work in progress (blocked by lxqt-globalkeys, libsysstat, and liblxqt-mount)
* lxqt-qtplugin: need to write a whole new Qt5 platform plugin
* lxqt-config: no
* lxqt-config-randr: no
* lxqt-lightdm-greeter: no
* obconf-qt: no
* lximage-qt: no
* compton-conf: no
* lxqt-appswitcher: no