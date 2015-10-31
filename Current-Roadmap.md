# Roadmap 0.10
I'd like to increase our focus here. We don't have a lot of manpower and we should try to use it more efficiently. The modularity we have has the side effect of some modules bitrotting away.

* [Increase our usage of KF5 modules](https://github.com/lxde/lxqt/wiki/KF5-usage-in-LXQt). We don't want to depend on everything and anything, but replacing an internal dependency by an external one (eg xrandr cli backend->kscreen; globalkeys -> kglobalaccel, etc) makes sense. Have to make sure that we're not introducing unnecessary dependencies downstream (and talk to incompetent package maintainers ;)). 
* Drop lxqt-openssh-askpass entirely, work with the ksshaskpass devs to make sure it can ship with very few deps. This just makes sense.
* *Proposed:* Hand off obconf-qt to the Openbox team. It would receive more love there than it does here, and will promote the use of an official qt port of obconf rather than "some dead project". It would also potentially share translations with obconf. 
* Make our life simpler in lxqt-admin. Currently it's unpackageable because of the dead liboobs dependency. Let's solve this with systemd. If someone wants to write alternatives for those, they can feel free and we can have them under our umbrella even - but we're stretched thin and they're no good to us like this; right now, lxqt-admin is simply not shipped downstream.
* Let's make 3rd party panel plugins a proper thing, with docs too. We have a lot of new panel plugins proposed but we need to be able to tell people how to make plugins without having to send them to *us* first. This will increase potential contributions.


Areas of focus

* Performance (@pcman)
* Power management (@lpereira)
* Multi monitor (@jleclanche)
* 3rd party panel plugins
* lximage-qt? The tool needs more love.