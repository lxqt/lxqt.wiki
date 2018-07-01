## Overview

As of May 2018 the LXQt project uses an woen [Weblate instance](https://weblate.lxqt.org) for translations except desktop files. We are working on a solution that include desktop files too. Potential translators should chose Weblate as the preferred translation tools, local translations with QtLinguist are still possible but not recommended.

## General approach

Just open https://weblate.lxqt.org and you are ready to go - one can create an account or use an existing github account for login. ( ... the read the docs should appear here - but the docs still need to be written ... )

### Desktop entry files

As mentioned above these are still comprised in distinct components' repositories like the one of [PCManFM-Qt](https://github.com/lxqt/pcmanfm-qt) where they reside in a folder `translations`. Translations are handled by snippets like `pcmanfm-qt_de.desktop` comprising nothing but the respective translation.
The most reasonable way to edit desktop entry files is just an arbitrary text editor.


