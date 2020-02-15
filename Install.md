# Installing

The following installation process has been tested on a clean Ubuntu 18.04 container.

- If you know how many CPU cores you have, pass the flag -j N to the `make` command in order to compile libraries faster. If you have 4 cores, replace all instructions `make` by `make -j 4`.
- If you are not in a container, some commands will require sudo permissions.

## Setting up the base system

```
apt-get update
apt-get install unzip wget git cmake libboost-all-dev
```

## Installing GeographicLib

```
wget https://sourceforge.net/projects/geographiclib/files/distrib/GeographicLib-1.50.1.tar.gz
tar xfpz GeographicLib-1.50.1.tar.gz
unzip -q GeographicLib-1.50.1.zip
cd GeographicLib-1.50.1
mkdir build && cd build
cmake ..
make
make install
```

## Installing nlohmann/json

```
git clone https://github.com/nlohmann/json.git
cd json
git checkout v3.7.3
mkdir build && cd build
cmake ..
make
make install
```

## Installing igclib

```
git clone https://github.com/igclib/igclib.git
cd igclib
mkdir build && cd build
cmake ..
make
(make install)
```
