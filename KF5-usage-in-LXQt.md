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