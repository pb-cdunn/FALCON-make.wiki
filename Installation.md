## Set-up

We have dropped **virtualenv**. But you may need to update your `PATH`

```sh
export PYTHONUSERBASE=$(pwd)/fc_env
export PATH=${PYTHONUSERBASE}/bin:${PATH}
```
* [[Environment]]

## Fetch repositories
You will need two python packges, `pypeFLOW` and `FALCON`, and some C packages,
e.g. `DALINGER` and `DAZZ_DB`.
```sh
cd ..
git submodule update --init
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
The latest build will be in your `$PATH`, installed in `${PYTHONUSERBASE}` (or `fc_env` if you failed to set it).