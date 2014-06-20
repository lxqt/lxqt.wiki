# Components with Qt5 support
* libfm: not needed
* liblxqt: yes (the XFitman part is X11 only and still requires XLib)
* libqtxdg: yes
* libsysstat: yes
* liblxqt-mount: yes (still in qt5 branch, not yet merged)
* lxqt-globalkeys: partial (lib and header names clash with qt4 version and require fix)
* lxmenu-data: not needed
* lxqt-about: yes
* lxqt-admin: yes
* lxqt-session: yes
* lxqt-notificationd: yes
* lxqt-common: not needed
* menu-cache: not needed
* pcmanfm-qt: yes
* lxqt-powermanagement: yes (the qt5 branch still need more testing)
* lxqt-openssh-askpass: yes (the qt5 branch still need more testing)
* lxqt-policykit: partial (can be compiled but may crash at runtime because libpolkit-agent-qt does not support qt5 in some distros, such as ubuntu. So it does not work properly. We need to link to qt5 version of libpolkit-agent-qt, too.)
* obconf-qt: yes
* compton-conf: yes

# Components without Qt5 support:
* lxqt-runner: no (blocked by lxqt-globalkeys)
* lxqt-panel: work in progress (blocked by lxqt-globalkeys)
* lxqt-qtplugin: need to write a whole new Qt5 platform plugin
* lxqt-config: no (blocked by lxqt-qtplugin since Qt5 deprecated Trolltech.conf file so we need a new platform plugin)
* lxqt-config-randr: no
* lximage-qt: no
* lxqt-lightdm-greeter: no (lower priority)
* lxqt-appswitcher: no (lower priority)