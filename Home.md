LXQt is the fusion of the LXDE-Qt and Razor-qt projects, as well as the continuation of the LXDE project.

For more information visit [our website](http://lxqt.org).

### Packaging

* Arch Linux: The stable release is available in community repo, packages' names are the same as upstream, a group `lxqt` exists and pulls all relevant ones. Latest VCS code is provided in AUR, packages' names are the same as upstream suffixed by '-git', meta-package `lxqt-desktop-git` pulls all of them.
* Debian
  * Official repositories: LXQt is available in Debian's official repositories as of Debian 9 "stretch" which represents the testing distribution as of
    11/2015.   
    There are metapackages `lxqt-core` providing core features and `lxqt` providing LXQt as a whole plus some additional applications not provided by LXQt
    itself.
  * Inofficial Siduction repositories: These were the first repositories providing Debian packages. They are still maintained as of 11/2015 besides LXQt is
    available in the official repos but may get modified and/or deleted in the not too distant future.   
    Repository key fingerprint is 15CBD88045C45076. Entries in sources.list[.d] are `deb[-src] <server>/lxqt <distribution> main` where
    * \<server\> is one of the URLs that can be deduced from http://forum.siduction.org/index.php?page=8 like `ftp://ftp.uni-stuttgart.de/siduction` or
      `ftp://ftp.spline.de/pub/siduction`.
    * \<distribution\> is either '\<codename stable distribution\>-backports' for Debian stable, right now `jessie-backports` or `unstable` which can be run
      on Debian testing among other. `experimental` is another flavour that can be run on Debian experimental in theory but isn't maintained most of the
      time due to its nature.
* Gentoo: LXQt 0.9.0 is available in official portage tree(gentoo repository). To install, "emerge lxqt-meta". Also you can find ebuild files for git snapshots in qt overlay. If you need, do "layman -a qt" and emerge them.
* Mageia: a meta-package to install LXQt on Mageia's latest release can be found on [http://mageia.madb.org/package/show/application/0/name/task-lxqt](http://mageia.madb.org/package/show/application/0/name/task-lxqt)
* Slackware: SlackBuilds for git snapshots are available on Ponce's `slackbuilds.org` fork for -current. (https://github.com/Ponce/slackbuilds)
`AlienBob`'s repository  (http://taper.alienbase.nl/mirrors/people/alien/slackbuilds/lxqt/) also offers 14.1 and -current binary packages for the latest stable 0.7.0 release and an unified SlackBuild for building all components from source.
* openSUSE: Git snapshots are available in `X11:LXQt:git`. Stable versions are available in `X11:LXQt` and are contained in openSUSE 13.2, openSUSE Leap 42.1 and Tumbleweed.
* Ubuntu, Derivatives: Daily builds from Git are available in PPA ppa:lubuntu-dev/lubuntu-daily, homepage https://launchpad.net/~lubuntu-dev/+archive/lubuntu-daily. Install metapackage lxqt-metapackage.   

#### Performance
It might be interesting to read on PCMan's [blogpost on performance](http://blog.lxde.org/?p=1333)
