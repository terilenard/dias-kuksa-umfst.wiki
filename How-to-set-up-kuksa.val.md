# How to set up kuksa.val

## Requirements
cmake 3.13 or higher

```
$ sudo apt install git cmake
$ sudo apt install libblkid-dev e2fslibs-dev libboost-all-dev libaudit-dev libssl-dev mosquitto libmosquitto-dev libglib2.0-dev
```

## Install kuksa.val

```
$ git clone --recursive https://github.com/eclipse/kuksa.val.git
$ cd kuksa.val
$ mkdir build
$ cd build
$ cmake ..
$ make
```