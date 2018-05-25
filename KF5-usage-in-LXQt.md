## Currently

* KWindowSystem (liblxqt)
 * Targeting for 1.0: Move dependency out of liblxqt and into apps that hard require it
 * liblxqt-mount -> Solid ([#143](https://github.com/lxde/lxqt-panel/pull/143))
 * lxqt-powermanagement -> Solid ([#12](https://github.com/lxde/lxqt-powermanagement/pull/12))
 * lxqt-config-monitor XRandR backend -> KScreen ([#502](https://github.com/lxde/lxqt/issues/502))

### Components to replace?
* lxqt-globalkeysd -> KGlobalAccel (Also see [172c2a7 in kglobalaccel](http://comments.gmane.org/gmane.comp.kde.cvs/1384948), [#505](https://github.com/lxde/lxqt/issues/505))
* lxqt-openssh-askpass -> ksshaskpass ([#362](https://github.com/lxde/lxqt/issues/362))
* libsysstat -> libstatgrab

#### qterminal
Can we talk to the KDE guys about turning their Konsole terminal widget into a proper KDE Framework? qtermwidget has a lot of issues which are not getting fixed because nobody really knows how it works, since it's just an old fork of konsole.