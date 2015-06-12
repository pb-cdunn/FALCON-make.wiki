## Environment variables

* `FALCON_PREFIX` should point to the virtualenv.
  * default is `../fc_env` (wrt to FALCON-make)
* `FALCON_WORKSPACE` is the directory of your submodules.
  * default is `../FALCON-modules` (wrt FALCON-make)

If you use the standard directory structure, then you will not need to set those.
```
integration-dir/
    FALCON-modules/
    FALCON-make/
    fc_env/
```

## Basic dependencies
Here is the environment this example used to construct a user space
python `virtualenv` for running Falcon.
```
uname -a
## Linux login14-biofx 3.13.0-24-generic #47-Ubuntu SMP Fri May 2 23:30:00 UTC 2014 x86_64 GNU/Linux

gcc --version
## gcc (Ubuntu 4.8.2-19ubuntu1) 4.8.2
## Copyright (C) 2013 Free Software Foundation, Inc.
## This is free software; see the source for copying conditions.  There is NO
## warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

make --version
## GNU Make 3.81
## Copyright (C) 2006  Free Software Foundation, Inc.
## This is free software; see the source for copying conditions.
## There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A
## PARTICULAR PURPOSE.

This program built for x86_64-pc-linux-gnu

python --version
## Python 2.7.6

# I do plan to move to Python 3 sometime.
```

## **virtualenv**
You do not need to *install* **virtualenv**, but you need access to it somehow. One way is [via GitHub](https://github.com/pypa/virtualenv).

Running `virtualenv` in a shared directory across the computational nodes:
```
virtualenv --no-site-packages  --always-copy   ./fc_env
## New python executable in /home/UNIXHOME/jchin/task2014/falcon_pb_github/fc_env/bin/python
## Installing setuptools, pip...done.
```

Activate the virtual environment:
```
. fc_env/bin/activate
which python
## fc_env/bin/python
```
