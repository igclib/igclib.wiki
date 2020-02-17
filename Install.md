# Installing

To use `igclib`, it is preferable to build the project from source.

## Building from source

The following installation process has been tested on a clean Ubuntu 18.04 container. If you are not in a container, some commands will require `sudo` permissions.

### Setting up the base system

In order to build the project from source, you will need some base tools.

```
apt-get update && apt-get -y upgrade
apt-get install git cmake build-essential libboost-all-dev libssl-dev
```

### Building and installing `igclib`

```
git clone https://github.com/igclib/igclib.git --recurse-submodules
mkdir igclib/build && cd igclib/build
cmake ..
make -j $(nproc) install
```

You should be good to go. You can verify your installation by running `igclib version`.

```
$ igclib version
igclib v0.1.0
```

### More info

A brief explanation of why each library is used.

* [Boost]()
* [GeographicLib]()
* [nlohmann/json]()
* [cpr]()