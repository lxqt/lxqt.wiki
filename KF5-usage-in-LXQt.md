## Currently

* kwindowsystem (liblxqt)
 * Targeting for 1.0: Move dependency out of liblxqt and into apps that hard require it
* kguiaddons (lxqt-panel plugins)

### Components to replace?
* lxqt-globalkeysd -> kglobalaccel (Also see [172c2a7 in kglobalaccel](http://comments.gmane.org/gmane.comp.kde.cvs/1384948), [#505](https://github.com/lxde/lxqt/issues/505))
* [lxqt-openssh-askpass -> ksshaskpass](https://github.com/lxde/lxqt/issues/362)
* liblxqt-mount -> solid
* libsysstat -> solid (is it possible?)
* lxqt-powermanagement -> solid (to a point?)
* lxqt-config-monitor XRandR backend -> KScreen ([#502](https://github.com/lxde/lxqt/issues/502))

#### qterminal
Can we talk to the KDE guys about turning their konsole terminal widget into a proper kde framework? qtermwidget has a lot of issues which are not getting fixed because nobody really knows how it works, since it's just an old fork of konsole.