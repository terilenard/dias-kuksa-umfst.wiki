# Docker kuksa.val
Before building the docker image, we strongly recommend to build it on a stronger machine, and then copy it on the raspberry pi.

## Requirements

Install docker
```
curl -sSL https://get.docker.com | sh
```
Add your current user in _docker_ group
```
sudo usermod -aG docker <user>
```

## Setup
Since kuksa.val does not provide a armhf docker image, we need to build it manually.

If you didn't cloned the kuksa.val repository then:
```
git clone --recursive https://github.com/eclipse/kuksa.val.git
```
Navigate to root directory in kuksa.val local repository and start building 
```
cd kuksa.val
```


Build:
```
docker buildx build --platform=linux/armhf -f ./docker/Dockerfile -t armhf/kuksa-val:myversion  .
```
Save the build image:
```
docker save -o armhf-kuksa.val armhf/kuksa-val:myversion
```
And now, you can copy the built image to raspberry pi:
```
scp armhf-kuksa.val <user>@raspberrypi:/<path>
```

Import the downloaded docker image
```
docker load -i armhf-kuksa.val 
```

Run
```
docker run -it --rm -v $HOME/kuksaval.config:/config  -p 127.0.0.1:8090:8090 -e LOG_LEVEL=ALL armhf-kuksa-val:myversion

```
# Manual build kuksa.val

## Requirements
cmake 3.13 or higher

```
sudo apt install git cmake python3-pip
```
```
sudo apt install libblkid-dev e2fslibs-dev libboost-all-dev libaudit-dev libssl-dev mosquitto libmosquitto-dev libglib2.0-dev
```

Clone helper DIAS repository
```
git clone https://github.com/junh-ki/dias_kuksa.git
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

## Install vehicle signal specification

```
git clone --recurse-submodules https://github.com/GENIVI/vehicle_signal_specification.git
```

Modify __Makefile__ TODO: add git link to Makefile

Install dependencies

```
pip3 install anytree deprecation stringcase pyyaml
```

Replace _spec_ directory from _vehicle_signal_specification_ with the DIAS one. Save the current __spec_
_ directory:
```
mv vehicle_signal_specification/spec vehicle_signal_specification/spec_
```
Copy the DIAS __spec__ directory
```
cp -r dias_kuksa/utils/in-vehicle/vss_structure_example/spec vehicle_signal_specification/
```
We need to roleback __vss-tools__ to a previous version:
```
cd vehicle_signal_specification/vss-tools
```

```
git checkout b287be7
```
Setup:
```
pip3 install -e .
```
```
pip3 install -r requirements.txt
```
Now we can build change directory to __vehicle_signal_specification__ and build
```
make
```

## Run kuksa.val
```
cd kuksa.val/build/src
```
```
./kuksa-val-server --vss ../../../vehicle_signal_specification/vss_rel_2.2-develop.json --insecure --log-level ALL
```

