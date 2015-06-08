## Basics
Here is the environment this example used to construct a user space
python `virtualenv` for running Falcon.
```
$ uname -a
Linux login14-biofx 3.13.0-24-generic #47-Ubuntu SMP Fri May 2 23:30:00 UTC 2014 x86_64 GNU/Linux

$ gcc --version
gcc (Ubuntu 4.8.2-19ubuntu1) 4.8.2
Copyright (C) 2013 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

$ make --version
GNU Make 3.81
Copyright (C) 2006  Free Software Foundation, Inc.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.

This program built for x86_64-pc-linux-gnu

$ python --version
Python 2.7.6

# I do plan to move to Python 3 sometime.
```

## **virtualenv**
You do not need to *install* **virtualenv**, but you need access to it somehow. One way is [via GitHub](https://github.com/pypa/virtualenv).

Running `virtualenv` in a shared directory across the computational nodes:
```
$ cd installation_dir
$ virtualenv --no-site-packages  --always-copy   $PWD/fc_env
New python executable in /home/UNIXHOME/jchin/task2014/falcon_pb_github/fc_env/bin/python
Installing setuptools, pip...done.
```

Activate the virtual environment:
```
$ . $PWD/fc_env/bin/activate
(fc_env) $ which python
installation_dir/fc_env/bin/python
```

## Dependencies
We will need two python packges, `pypeFLOW` and `FALCON`, and we need to compile the
`DALINGER` and `DAZZ_DB` code and put the binary executables into the virtual environment. That is all handled by [**FALCON-integrate**](https://github.com/pb-cdunn/FALCON-integrate/).

## Environment variables
Useful default are provided and can be over-ridden.

* `FALCON_WORKSPACE` - default is `../FALCON-workspace`
* `FALCON_PREFIX` - default is `../fc_env`

## Build and install
Given that environment and those dependencies:
```
make -j install
```