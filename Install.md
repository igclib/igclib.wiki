# Installing

To use `igclib`, you can either use a compiled release or build the project from source.

## Using a release

- soon ™

## Building from source

The following installation process has been tested on a clean Ubuntu 18.04 container. If you are not in a container, some commands will require `sudo` permissions.

### Setting up the base system

In order to build the project from source, you will need some base tools.

```
apt-get update && apt-get upgrade
apt-get install git cmake build-essentials libboost-all-dev
```

### Installing [GeographicLib](https://geographiclib.sourceforge.io/)

```
git clone git://git.code.sourceforge.net/p/geographiclib/code geographiclib
mkdir geographiclib/build && cd geographiclib/build
cmake ..
make -j $(nproc)
make install
```

### Installing [nlohmann/json](https://github.com/nlohmann/json.git)

```
git clone https://github.com/nlohmann/json.git
cd json
git checkout v3.7.3
mkdir build && cd build
cmake ..
make -j $(nproc)
make install
```

### Installing [igclib](https://github.com/igclib/igclib.git)

```
git clone https://github.com/igclib/igclib.git
cd igclib
mkdir build && cd build
cmake ..
make -j $(nproc)
(make install)
```
