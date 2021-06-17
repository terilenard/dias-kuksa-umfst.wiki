# How to set up kuksa.val

## Requirements
cmake 3.13 or higher

```
sudo apt install git cmake
```
```
sudo apt install libblkid-dev e2fslibs-dev libboost-all-dev libaudit-dev libssl-dev mosquitto libmosquitto-dev libglib2.0-dev
```

## Increase swap size

Temporary turn off swapping:
```
sudo dphys-swapfile swapoff
```

Edit as root in __/etc/dphys-swapfile__ the variable __CONF_SWAPSIZE__:
```
CONF_SWAPSIZE=1024
```

```
sudo nano /etc/dphys-swapfile
```

Initialize and turn on swapping
```
sudo dphys-swapfile setup
```
```
sudo dphys-swapfile start
```

## Install kuksa.val

```
git clone --recursive https://github.com/eclipse/kuksa.val.git
```
```
cd kuksa.val
```
```
mkdir build
```
```
cd build
```
```
cmake ..
```

```
make
```