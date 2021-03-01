As of December 2020 pre-compiled binary packages are provided by all major Linux distributions.   

Basic knowledge of the respective package management tools is required and not within the scope of this wiki. Please refer to the documentation of the distribution you're using.   

## Arch Linux

The stable release is available in community repo, packages' names are the same as upstream. A group `lxqt` exists and pulls all relevant ones.

Latest VCS code is provided in the AUR, packages' names are the same as upstream suffixed by `-git`, meta-package `lxqt-desktop-git` pulls all of them. Unofficial prebuilt -git packages, which are maintained by @yan12125, are available from the [archlinuxcn](https://github.com/archlinuxcn/repo) repository.

## Manjaro

Nearly identical as Arch Linux. Note that prebuilt packages from the archlinuxcn repository mentioned above only support Arch Linux, and running them on Manjaro may lead to errors.

## Debian, Derivatives

### Debian

The stable release of LXQt 0.14.x is available in Debian's official repositories as of Debian 10 "buster". There are metapackages `lxqt-core` providing core features and `lxqt` providing LXQt as a whole plus some additional applications.   

### Siduction

Siduction used to provide repositories which could be used on Debian as well earlier but these have been abandoned in favour of the official Debian repositories.   

### Ubuntu, Derivatives

#### official repositories

LXQt is available in the official repositories as of Ubuntu 18.04 "Bionic Beaver" and later. Note the current release 0.16 hasn't been included in Ubuntu so far and is expected to be available in 21.10 only. Newest version is 0.15, available in Lubuntu 20.10 "Groovy" and 21.04 "Hirsute".
The metapackages are the same as in Debian.   

#### PPAs

At the moment no ppa repositories are recommended, existing ones are outdated.

## Fedora

LXQt is included in the official repositories. A corresponding group "lxqt" is available as well.   

## Gentoo

LXQt stable is available in official portage tree (gentoo repository). To install, "emerge lxqt-meta".   
ebuild files for git snapshots can be found in qt overlay. If you need, do "layman -a qt" and emerge them.   

## Mageia

A meta-package to install LXQt on Mageia's latest release can be found on [http://mageia.madb.org/package/show/application/0/name/task-lxqt](http://mageia.madb.org/package/show/application/0/name/task-lxqt).   

## ROSA Linux

LXQt is available in ROSA Desktop Fresh as of R6. From a running instance LXQt can be installed by `task-lxqt`, ISO images providing LXQt are available, too. See https://wiki.rosalab.ru/en/index.php/LXQt.   

## Slackware

SlackBuilds for git snapshots are available on Ponce's `slackbuilds.org` fork for -current (https://github.com/Ponce/slackbuilds). `AlienBob`'s repository (http://taper.alienbase.nl/mirrors/people/alien/slackbuilds/lxqt/) also offers 14.1 and -current binary packages for the latest stable 0.7.0 release and an unified SlackBuild for building all components from source.   

## openSUSE

Stable versions are maintained in `X11:LXQt` and included in openSUSE Leap 42.1 and Tumbleweed. LXQt can be installed via the LXQt pattern: `zypper in -t pattern lxqt`, or via clicking on the pattern in YaST Sofware or by installing every component individually. More information can be found in the [openSUSE Wiki](https://en.opensuse.org/LXQT).   
Git snapshots are available in `X11:LXQt:git`.   
