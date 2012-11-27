A new build system for rg3/youtube-dl

# Characteristics and features
* Central point: how do we want the user to be able to install? (pip, make, download...) should be easy to guess, or accomodate every way
* Platforms: zipfile, exe, linux packaging, git checkout ?
* One code base for Python 2 and Python 3
* Building from Makefile or setup.py? unified or keep both ?
* What about the other generated files ? (README.md, bash completion, man page) How to make them easy to install ? How to still provide enough information about the depot ?
 * IMHO (FiloSottile) we should remove them from the tree and let the user build them from README.md with `make docs` and install with `make install`
 * gcmalloc: maybe just keeping the README to know what the depot is about. Create a minimal readme ?
 * Yup, I thought about keeping only the README, updated at every interested commit, and generating on demand all the rest. This is also quite git philosophy, not blocking simple merges.
* GPG sign tags and downloads
* Slightly unrelated: setup.py ready for PyPI (for pip and easy_install)
* A real one-shoot release.sh script, with docs update

# Cleaning
* Modularity of the IE ? later ? (currently working on something related! @FiloSottile)

# Testing
* Travis-CI (@rg3)
* [Periodic builds](http://traviscron.pythonanywhere.com)
* mailing hook for travis.
* testing the update ? cloning an old version then trying to run it should update it.
* *modularize, putting the test videos data in a json, and make a metatest, that tests for fields in info_dict and for their encodings (UNICODE) and skips if not _WORKING*

# Infrastructure
* Win: @fraca7 buildbot (Thanks!)
* GH Downloads section (?) using the GH api
* I can provide a wm for youtube-dl at my local hackerspace (http://hackerspaces.org/wiki/FIXME) (@gcmalloc)

# Transition
* How to switch from one download location to the new ?
* Do we have the right to upload to the rg3 depot ?
* what about the old version ? Do we take them from the repository ?

# Related bugs
* Remove exe builds - and general discussion [#548](https://github.com/rg3/youtube-dl/issues/548)
* Remove binary files from repo [#423](https://github.com/rg3/youtube-dl/issues/423)
* setup.py and packaging [#412](https://github.com/rg3/youtube-dl/issues/412) and [#460](https://github.com/rg3/youtube-dl/issues/460)
* GPG signing [#479](https://github.com/rg3/youtube-dl/issues/479)
* Travis hook [#490](https://github.com/rg3/youtube-dl/issues/490)
* Update fail when GH in maintainance mode [#399](https://github.com/rg3/youtube-dl/issues/399)

# Where to do it ?
* pull request to https://github.com/FiloSottile/youtube-dl then a single pull request to the rg3 repository (Yeah! Getting FiloSottile/youtube-dl to 2012.11.28...)

# Comunication
* [irc://irc.freenode.net/youtube-dl](irc://irc.freenode.net/youtube-dl)
* Use the issuetracker as mailing list + forum, and irc/pull requests for dev discussions?