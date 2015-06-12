## Set-up

You will need an active **virtualenv**.

```sh
export FALCON_PREFIX=fc_env
mkdir -p ${FALCON_PREFIX}
virtualenv -p $(shell which python2.7) --no-site-packages  --always-copy ${FALCON_PREFIX}
. ${FALCON_PREFIX}/bin/activate
```
* [[Environment]]

## Fetch repositories
You will need two python packges, `pypeFLOW` and `FALCON`, and two C packages,
`DALINGER` and `DAZZ_DB`.
```sh
git clone git://github.com/pb-cdunn/FALCON-modules.git
cd FALCON-modules
git submodule update --init
cd ..
git clone git://github.com/pb-cdunn/FALCON-make.git
```
## Build and install
We need to install the dependencies into the virtual environment:
```sh
cd FALCON-make
make
```
Parallel builds should work fine. On a 48-core machine:
```sh
make clean
time make -j
## real    0m4.163s
## user    0m51.687s
## sys     0m7.801s
```
After that, you can re-make at any time. Incremental builds should be fine:
```sh
time make -j
## real    0m1.389s
## user    0m0.566s
## sys     0m0.832s
```
The latest build will be in your `$PATH`, installed in `${FALCON_PERFIX}`.
