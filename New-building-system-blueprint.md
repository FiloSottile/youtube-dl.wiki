A new build system for rg3/youtube-dl

# Characteristics and features
* Platforms: zipfile, 2to3, exe
* Building from Makefile or setup.py?
* What about the other generated files? (README.md, bash completion, man page) How to make them easy to install?
 * IMHO (FiloSottile) we should remove them from the tree and let the user build them from README.md with `make docs` and install with `make install`
* GPG sign tags and downloads
* Slightly unrelated: setup.py ready for PyPI (for pip and easy_install)

## Testing
* Travis-CI
* [Periodic builds](http://traviscron.pythonanywhere.com)

# Infrastructure
* Win: @fraca7 buildbot (Thanks!)
* GH Downloads section (?)

# Transition
* How to switch from one download location to the new?

# Related bugs
* Remove exe builds - and general discussion [548](https://github.com/rg3/youtube-dl/issues/548)
