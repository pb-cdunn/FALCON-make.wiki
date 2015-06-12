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
make -j
```
Parallel builds should work fine.

After that, you can re-make at any time. The latest build will be in your `$PATH`, installed in `${FALCON_PERFIX}`.
