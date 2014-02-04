# Introduction

ConfigObj is a simple but powerful config file reader and writer: an ini file round tripper. Its main feature is that it is very easy to use, with a straightforward programmer's interface and a simple syntax for config files. It has lots of other features though:
- Nested sections (subsections), to any level
- List values
- Multiple line values
- String interpolation (substitution)
- Integrated with a powerful validation system
-- including automatic type checking/conversion
-- repeated sections
-- and allowing default values
- When writing out config files, ConfigObj preserves all comments and the order of members and sections
- Many useful methods and options for working with configuration files (like the 'reload' method)
- Full Unicode support

For support and bug reports please use the ConfigObj [Mailing List](http://lists.sourceforge.net/lists/listinfo/configobj-develop) or our [issue tracker](https://github.com/DiffSK/configobj/issues) here on Github.

# Installing

The current version is 5.0.0, as of February 2014. ConfigObj 5 is stable and mature. We still expect to pick up a few bugs along the way though; please file an issue in our [issue tracker](https://github.com/DiffSK/configobj/issues) if you find any.

ConfigObj has a source distribution on PyPI, so you can install with pip or easy_install, e.g.

```bash
$ easy_install configobj
```

You could also download and extract the archive and install it with

```bash
$ python setup.py install
```

ConfigObj is a single file, so you can download configobj.py and validate.py directly from [our repo](https://github.com/DiffSK/configobj).  Alternatively, you could clone the repo with

```bash
$ git clone https://github.com/DiffSK/configobj
```

# ConfigObj in the Real World

ConfigObj is widely used. Projects using it include:

- [Bazaar](http://bazaar-ng.org/) is a Python distributed VCS (Version Control System).  ConfigObj is used to read bazaar.conf and branches.conf.
- [Chandler](http://chandler.osafoundation.org/) is a Python and [wxPython](http://www.wxpython.org/) Personal Information Manager, being developed by the [OSAFoundation](http://www.osafoundation.org/).
- [matplotlib](http://matplotlib.sourceforge.net/) is a 2D plotting library.
- [IPython](http://ipython.scipy.org/moin/) is an enhanced interactive Python shell. IPython uses ConfigObj in a module called 'TConfig' that combines it with enthought [Traits](http://code.enthought.com/traits/): [tconfig](http://ipython.scipy.org/ipython/ipython/browser/ipython/branches/saw/sandbox/tconfig).
- [Elisa - the Fluendo Mediacenter](http://elisa.fluendo.com/) is an open source cross-platform media center solution designed to be simple for people not particularly familiar with computers.