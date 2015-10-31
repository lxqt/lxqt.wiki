Pootle no longer tightly couples with git. So here's what I'm thinking we should set up:

* A single "lxqt-translations" repository
* Same on Pootle, but with translations contextualized somehow
* Building with translations involves getting translations from that repo somehow. Submodules? Or maybe we even actually ship translations from lxqt-common?
* Building from git has to be easy, so by default, projects are *untranslated*. 