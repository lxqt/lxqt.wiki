# Components with Qt5 support
* libfm: not needed
* liblxqt: yes (the XFitman part is X11 only and still requires XLib)
* libqtxdg: yes
* libsysstat: yes
* liblxqt-mount: yes
* lxqt-globalkeys: yes
* lxqt-panel: yes (still in qt5 branch, not yet merged)
* lxmenu-data: not needed
* lxqt-about: yes
* lxqt-admin: yes
* lxqt-session: yes
* lxqt-notificationd: yes
* lxqt-common: not needed
* lxqt-runner: yes (the qt5 branch still need more testing)
* lxqt-qtplugin: partial (need to support more Qt settings)
* menu-cache: not needed
* pcmanfm-qt: yes
* lxqt-powermanagement: yes (the qt5 branch still need more testing)
* lxqt-openssh-askpass: yes (the qt5 branch still need more testing)
* lxqt-policykit: partial (can be compiled but may crash at runtime because libpolkit-agent-qt does not support qt5 in some distros, such as ubuntu. So it does not work properly. We need to link to qt5 version of libpolkit-agent-qt, too.)
* lxqt-config: almost ready (Qt5 deprecated Trolltech.conf file and we moved the settings to lxqt.conf)
* obconf-qt: yes
* compton-conf: yes

# Components without Qt5 support:
* lxqt-config-randr: work in progress
* lximage-qt: no (blocked by pcmanfm-qt, need to add libfm-qt5)
* lxqt-lightdm-greeter: no (lower priority)
* lxqt-appswitcher: no (lower priority)

# Unresolved problems
* Qt 5 removed quite some X11 related features and provided NO replacement.
* KDE developers documented several of them: https://community.kde.org/KWin/Qt5
