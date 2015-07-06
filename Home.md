LXQt is the fusion of the LXDE-Qt and Razor-qt projects, as well as the continuation of the LXDE project.

For more information visit [our website](http://lxqt.org).

### Packaging

* Arch Linux: The stable release is available in community repo, packages' names are the same as upstream, a group `lxqt` exists and pulls all relevant ones. Latest VCS code is provided in AUR, packages' names are the same as upstream suffixed by '-git', meta-package `lxqt-desktop-git` pulls all of them.
* openSUSE: Git snapshots are available in `devel:cloverleaf:lxqt`. Stable versions are available in `X11:lxde` and Factory.
* Ubuntu: Daily builds from git available in ppa:lubuntu-dev/lubuntu-daily (https://launchpad.net/~lubuntu-dev/+archive/lubuntu-daily), install packages lxqt-metapackage and lxqt-leave (as of 2015-06-03, see lxqt issue [#653](https://github.com/lxde/lxqt/issues/653)).
* Gentoo: LXQt 0.9.0 is available in official portage tree(gentoo repository). To install, "emerge lxqt-meta". Also you can find ebuild files for git snapshots in qt overlay. If you need, do "layman -a qt" and emerge them.
* Mageia: a meta-package to install LXQt on Mageia's latest release can be found on [http://mageia.madb.org/package/show/application/0/name/task-lxqt](http://mageia.madb.org/package/show/application/0/name/task-lxqt)
* Slackware: SlackBuilds for git snapshots are available on Ponce's `slackbuilds.org` fork for -current. (https://github.com/Ponce/slackbuilds)
`AlienBob`'s repository  (http://taper.alienbase.nl/mirrors/people/alien/slackbuilds/lxqt/) also offers 14.1 and -current binary packages for the latest stable 0.7.0 release and an unified SlackBuild for building all components from source.

#### Performance
It might be interesting to read on PCMan's [blogpost on performance](http://blog.lxde.org/?p=1333)
