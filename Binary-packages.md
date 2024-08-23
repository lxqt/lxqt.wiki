Pre-compiled binary packages are provided by all major Linux and BSD distributions.   

Basic knowledge of the respective package management tools is required and not within the scope of this wiki. Please refer to the documentation of the distribution you're using.   

For a list of LXQt versions on various distributions, please check https://repology.org/project/lxqt-session/versions.

***If your distribution has an older package version, please do not report bugs on Github, but rather on their respective bug trackers.
If you want the latest LXQt on such a distribution you can build it using the instructions [here](https://github.com/lxqt/lxqt/wiki/Building-from-source).***

## Arch Linux

The stable release is available in community repo, packages' names are the same as upstream. A group `lxqt` exists and pulls all relevant ones.

Latest VCS code is provided in the AUR, packages' names are the same as upstream suffixed by `-git`, meta-package `lxqt-desktop-git` pulls all of them. Unofficial prebuilt -git packages, which are maintained by @yan12125, are available from the [archlinuxcn](https://github.com/archlinuxcn/repo) repository.

## Manjaro

Nearly identical as Arch Linux. Note that prebuilt packages from the archlinuxcn repository mentioned above only support Arch Linux, and running them on Manjaro may lead to errors.

## Debian, Derivatives

### Debian

LXQt is available in Debian's official repositories (LXQt 1.2.0 in Debian 12 "bookworm" and LXQt 0.16.x in Debian 11 "bullseye"). There are metapackages `lxqt-core` providing core features and `lxqt` providing LXQt as a whole plus some additional applications.   

### Ubuntu, Derivatives

#### official repositories

LXQt is available in the official repositories as of Ubuntu 18.04 "Bionic Beaver" and later. Note that the current release 1.4.0 hasn't been included in Ubuntu so far and is expected to be available in 24.10 only. Newest version is 1.3.0, available in Lubuntu 24.04 Noble "Numbat"
The metapackages are the same as in Debian.   

#### PPAs

A ppa with LXQt 1.4.x packages for Ubuntu "Jammy Jellyfish" 22.04 LTS and 24.04 "Noble Numbat" is [available](https://launchpad.net/~lubuntu-dev/+archive/ubuntu/backports/+packages),

## Fedora

LXQt is included in the official repositories. A corresponding group "lxqt" is available as well.   

## FreeBSD

LXQt is available in the official repositories. You can find information about installing [here](https://wiki.freebsd.org/LXQt).

## Gentoo

LXQt stable releases are made available via the official Gentoo repository.  You can find information about installing [here](https://wiki.gentoo.org/wiki/LXQt).

Additionally, "live ebuilds" using git commits can be found from the Qt overlay.


## Mageia

A meta-package to install LXQt on Mageia's latest release can be found [here](http://mageia.madb.org/package/show/application/0/name/task-lxqt).   

ROSA Linux

LXQt is available in ROSA Desktop Fresh as of R12. From a running instance LXQt can be installed by `task-lxqt`, ISO images providing LXQt are available, too. See http://wiki.rosalab.ru/en/index.php/ROSA_Release.   

## openSUSE

Stable versions are maintained in `X11:LXQt` and included in openSUSE Leap 15.3 and Tumbleweed. LXQt can be installed via the LXQt pattern: `zypper in -t pattern lxqt`, or via clicking on the pattern in YaST Sofware or by installing every component individually. More information can be found in the [openSUSE Wiki](https://en.opensuse.org/LXQT).   
Git snapshots are available in `X11:LXQt:git`.   

