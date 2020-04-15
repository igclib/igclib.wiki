# Installing

To use `igclib`, it is preferable to build the project from source. Once it is stable enough, I might release compiled binaries.

## Building from source

The following installation process has been tested on a clean Ubuntu 18.04 container. If you are not in a container, some commands will require `sudo` permissions.

### Setting up the base system

In order to build the project from source, you will need some base tools.

```
apt-get update
apt-get -y upgrade
apt-get -y install git cmake build-essential libboost-all-dev libssl-dev
```

### Building and installing `igclib`

```
git clone https://github.com/igclib/igclib.git --recurse-submodules
cd igclib
make install
```

You should be good to go. You can verify your installation by running `igclib version`.

```
$ igclib version
igclib v0.1.1
```

### More info

A brief explanation of why each library is used.

* [Boost](https://www.boost.org/)
  - Geospatial index for airspace checking
  - String manipulation utilities
* [GeographicLib](https://geographiclib.sourceforge.io/html/)
  - WGS84 geographic computations (distance, projection, heading)
* [nlohmann/json](https://nlohmann.github.io/json/)
  - JSON serialization of output files
* [cpr](https://whoshuu.github.io/cpr/)
  - API requests : ground relative altitudes of flight
* [dlib](http://dlib.net/)
  - Nonlinear optimization for distance minimization