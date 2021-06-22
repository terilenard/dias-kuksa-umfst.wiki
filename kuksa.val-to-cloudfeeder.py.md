
## Requirements
```
sudo apt-get install mosquitto mosquitto-clients
```
```
pip3 install pygments cmd2
```

## Setup

Create a separate directory for the cloud feeder:
```
mkdir -p kuksa.val/clients/vss-testclient/
```
Copy required files from the __dias-kuksa__ repository:
```
cp dias_kuksa/utils/in-vehicle/cloudfeeder_telemetry/cloudfeeder.py kuksa.val/clients/vss-testclient/
```
```
cp dias_kuksa/utils/in-vehicle/cloudfeeder_telemetry/preprocessor_bosch.py kuksa.val/clients/vss-testclient/
```