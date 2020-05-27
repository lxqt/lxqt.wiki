## Overview

In the long run translations shall get handled by [Pootle](http://pootle.translatehouse.org), a web interface similar to [Transifex](https://www.transifex.com/). Unfortunately there's quite a number of issues regarding this solution.   
So for now we have to ask potential translators to take a less convenient approach which involves dealing with local checkouts of the LXQt components' [VCS](https://en.wikipedia.org/wiki/Version_control) ([Git](https://git-scm.com/)) repositories as well as editing files manually.

Files in this regard are the so-called [TS](http://doc.qt.io/qt-5/linguist-ts-file-format.html) files which belong to the [Qt Linguist](http://doc.qt.io/qt-5/qtlinguist-index.html) framework and cover the actual GUI translations as well as desktop entry files according to the [Desktop Entry Specification](http://www.freedesktop.org/wiki/Specifications/desktop-entry-spec/) which are used in panel menus and the likes.

This page depicts the general approach and the distinction between language and country specific translations which represents an important aspect translators need to bear in mind.

## General approach

1.  Prerequisites: Make sure Git is available via CLI on your local system. Create a GitHub account.
1.  Prepare Git repositories
  * [Fork](https://help.github.com/articles/fork-a-repo/) the repository into your GitHub account: Log into GitHub and hit the corresponding button in the
    upper right of the repository's page like the one of [PCManFM-Qt](https://github.com/lxde/pcmanfm-qt) which will be referred to in this text.
  * Prepare a local copy: [Clone](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) a local copy of the repository in question   
    `$ git clone https://github.com/lxde/pcmanfm-qt.git`   
    Change into the directory created that way and complement the remote repositories with your own GitHub account   
    `$ git remote add foobar https://github.com/foobar/pcmanfm-qt.git`   
    where foobar is your username on GitHub (note it has to be replaced two times). Update the local information   
    `$ git fetch --all --prune`   
    Create a branch to do the actual work like e. g.   
    `$ git checkout -b transl_xx`   
    where "xx" is a code corresponding to the language like en, ar, fa or ru. This isn't mandatory but using a branch other than the default master branch
    makes a lot of sense.
1.  Translate TS file(s): All translations are summarized in a directory `translations`, naming of files is covered in section
    [Language vs. country specific translations](https://github.com/pmattern/lxqt/wiki/Translation#language-vs-country-specific-translations).
  * Look for this directory and check whether the TS file of the translation in question, say `pcmanfm-qt_de.ts`, already exists. If the file doesn't exist
    yet, copy the template TS file, here `pcmanfm-qt.ts`, as needed.
  * Edit the TS file. While this can be done manually in any arbitrary text editor the use of [Qt Linguist](http://doc.qt.io/qt-5/linguist-translators.html)
    which is provided by all major Linux distributions is strongly recommended. Among other this
    tool indicates mistakes regarding the syntax of translations and gives an overview which strings have already been translated and which haven't.
    Also, a mockup of the majority of GUI objects which are translated is provided making the translation much easier.
1. Sometimes desktop entry files `*.desktop` like `pcmanfm-qt.desktop` are available and need to get translated, too.   
  Translations of `*.desktop` files are handled by snippets like `pcmanfm-qt_de.desktop` comprising nothing but the respective translation. In contrast to
  TS files the template normally isn't in directory `translations` as well but in its parent directory and suffixed by `.in`, see e. g.
  [pcmanfm-qt.desktop.in](https://github.com/lxde/pcmanfm-qt/tree/master/pcmanfm/).   
  The most reasonable way to edit desktop entry files is just an arbitrary text editor.
1. Sum up your work in a [commit](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) and upload.
  * Check whether Git is aware of all modified files   
    `$ git status`   
    This should output all files that were edited but no additional changes.
  * Make a commit   
    `$ git add . && git commit`   
    The latter will bring up an editor to file a commit message. The first line should be a comprehensive summary of the work that was done. Separated by a
    blank line an additional, more verbose comment may be added. Limiting all these lines to 68 digits makes the text more readable in GitHub's web
    interface.   
    Instead of `git commit` you may run   
    `$ git commit -m <summary>`   
    (\< \> placeholder only) which allows for making the commit and filing a summary as stated above but no further comment without using an editor.
  * Push the commit to your own repository   
    `$ git push --set-upstream foobar transl_xx:transl_xx`   
    You will need your GitHub credentials.
1. Submit a [Pull Request](https://help.github.com/articles/using-pull-requests/) via GitHub's web interface.
1. Addendum - editing existing commits: Maybe you need to fix an error or edit your work in some other way. This can be done as follows:
  * Edit the same way as depicted in steps 3. and 4.
  * [Amend](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History#Changing-the-Last-Commit) a new commit to the preexisting one   
    `$ git status`   
    and if that's okay (see above)   
    `$ git add . && git commit --amend`   
    If more than one preexisting commit is involved you may rather
    [squash](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History#Changing-Multiple-Commit-Messages) commit(s) into previous ones.   
    Either way you may or may not change the commit message. Not changing means to remove an additional blank line that's added to the preexisting comment
    automatically.
    Make sure that the number of commits is adequate. In particular the number of commits should never be larger than the number of modified files.
  * Push your changes to your own account   
    `$ git push --force foobar transl_xx:transl_xx`   
    This will automatically update an eventual PR as well.

To get accustomed to Git the [Git book](https://git-scm.com/book/) referenced above already can be recommended as an excellent source.

## Language vs. country specific translations

The Qt translation framework allows for distinguishing language from country specific translations which does have some implications that should get considered by translators.

### Glossary

Language specific translations are meant to cover a language independently from a particular country. Corresponding files feature a single double-digit lower-case code referring to the language only like "pt" in `lxqt-panel_pt.ts` for Portuguese.   
Country specific translations are meant to address a language variant that's spoken in a particular country only. Corresponding files feature an additional double-digit code in capital letters referring to a particular country like "BR" in `lxqt-panel_pt_BR.ts` for Brazil.   

Either way the code(s) have to be reflected in the TS files' headers as well like   
`<TS version="2.1" language="pt">`.   
or   
`<TS version="2.1" language="pt_BR">`   
This can get handled by Qt Linguist, too (menu `Edit` - `Translation File Settings`).

### Need for country specific translations

Frequently these aren't needed at all. E. g. German gets spoken in several countries and plenty of differences exist. But these do not affect the technical terms used by LXQt in any way.   
In Portuguese many of the technical terms used by LXQt are different in Brazil or Portugal, though. Corresponding country specific variants are hence needed.

So first of all a translator should think about the need of country specific translations. Questions can be asked in the Pull Request's comment and be discussed with other native speakers.   
If country specific translations aren't needed a single language specific translation like `de` will do (and the next paragraph doesn't matter any longer).

### Country specific translations vs. system locale

The locale used by a running system as indicated by the output of `$ locale` on Linux will be country specific most of the time like in this example
```
$ locale 
LANG=de_DE.UTF-8
LC_CTYPE="de_DE.UTF-8"
LC_NUMERIC="de_DE.UTF-8"
[...]
```
Note the string `de_*DE*`. The encoding, usually `UTF-8` nowadays, frequently `ISO-8859-1` earlier, doesn't matter in this context.

It is important to note that country specific translations are only used when a system's locale is set to the same country.   
E. g. a Portuguese translation `pt_BR` is only used when a running system's locale is `pt_BR`, too. This translation does *not* get used if the system's locale is `pt_PT` (Portugal).   
This means that no Portuguese translation is used at all should a system's locale be set to `pt_PT` and `pt_BR` be the only Portuguese translation that's available.

Language specific files will always be used as fallback.   
E. g. if two translations `pt_BR` and `pt` are available and a system's locale is set to `pt_PT` translation `pt` will be used.

As a consequence a country agnostic translation like `pt` should be provided even if country specific translations are basically needed as long as not all of them are available yet.   
This should be done in order to have a fallback as depicted above. It's still better to use a translation that eventually doesn't fit the country of a running system's locale than no translation at all resulting in an English GUI.
