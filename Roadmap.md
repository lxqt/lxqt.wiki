# Roadmap 0.11
Some of these carried over from 0.10.

Thinking Q1-Q2 2016 for a release? Let's make sure we do point-releases this time if anything needs it. If we do that, we should try to figure out how to make components show their own version (rather than liblxqt's version)?


* Dependencies
 * Qt 5.4 required
 * CMake 3.0.2 required
 * C++11 support required
* General
 * Improving dev documentation
  * Getting started in contributing
  * theming docs (@intialonso?)
  * Better roadmaps ;)
 * Fixing our man pages.
  * Auto update versions from cmake (@luis-pereira)
  * man syntax sucks. rst2man? (@jleclanche)
 * README.md for everything!
* libsysstat
 * Keep looking into dropping it in favour of libs we don't maintain.
* globalkeys
 * look into kglobalaccel again
* monitor config
 * talk to dvratil about adding gamma/brightness to libkscreen
 * Screen updates daemon (work with dvratil again)
* libfm
 * Ships libfm-pref-apps and lxshortcut. That needs to be fixed.
* lxqt-openssh-askpass: Look into merging with ksshaskpass again, or create a single app...
* lxqt-admin
 * for the love of god we need to drop liboobs
* lximage-qt
 * Make it suck a bit less. I'll do a ux pass on it (@jleclanche)
* lxqt-panel
 * Third party plugins didnt happen for 0.10 :( We should make sure they do for 0.11+
* lxqt-about: Would it make sense to merge it into lxqt-session?
* Web services (@jleclanche)
 * https for all our domains (once LE applications go through)
 * lxqt.org: Update screenshots, showcase themes?
 * Pootle. I'll give another shot at setting it up for qt now that 2.7.2 is out.
 * Mailing lists *have* to move to lists.lxde.org. I'll think about it...