# Getting started for new developers

This page has some instructions for getting up and running with development for new developers.

## Ubuntu Linux 14.04 (Trusty)

This version of Ubuntu Linux matches the version used by Travis to run the test suites. If you want the best chance of avoiding any distro-specific errors, this is the one to go for.

Firstly, clone the repo:

```console
$ git clone https://github.com/cuspaceflight/firefish
$ cd firefish
```

Since this is the same version of Ubuntu as the Travis CI system uses, we can re-use the install script:

```console
$ sudo apt-get -y install python python3 python-pip
$ pip install --user --upgrade tox # use --user to avoid messing up any system packages
$ provision/travis/install.sh # Good for Ubuntu 14.04 in general
```

> Aside: Do *not* install the packaged version of tox, i.e. the ``python-tox`` package. This version is too old for our needs.

You will probably have to enter your password so that changes can be made to the system. Additionally, you'll need to make sure the some development packages are installed to allow things like numpy and matplotlib to be built:

```console
$ sudo apt-get -y install python-dev python3-dev libfreetype6-dev libpng12-dev
```

At this point you're almost ready to go. OpenFOAM does not install itself in the usual location for Linux utilities and so one has to run a script each time one logs in. The easiest way to arrange this is to add a line to the ``.bashrc`` configuration file:

```console
$ echo "source /opt/openfoam30/etc/bashrc" >>~/.bashrc
```

**Close the terminal and re-open.** You can check if OpenFOAM is now activated by running the ``icoFoam`` utility. It will error but hopefully the error will be from the ``icoFoam`` utility and not some variant on "command not found".

Navigate back to the ``firefish`` directory and try running tox:

```console
$ pwd # check which directory we're in
/something/which/ends/with/firefish
$ ~/.local/bin/tox # need ~/.local since we installed tox via --user above
```

> Pro-tip: adding the line ``export PATH="$HOME/.local/bin:$PATH"`` to the ``.bashrc`` file will let you run tox by simply typing ``tox``.

The test suite should run successfully.
