
The steps bellow should be followed additionally to the DIAS Kuksa Guide in this [section](https://dias-kuksa-doc.readthedocs.io/en/latest/contents/invehicle.html#kuksa-val-dbcfeeder-py-setup)

## Requirements
```
pip3 install python-can cantools serial websockets
```
A .dbc file will be used by the _dbcfeeder.py_:
```
can-db.dbc
```
DIAS kuksa.val fork repository. Clone the repository if it was not already cloned:
```
mkdir dias_kuksa.val
```
```
cd dias_kuksa.val
```
```
git clone https://github.com/junh-ki/kuksa.val.git
```

## Setup

Copy required files from dias _kuksa.val_ fork to your local __kuksa.val__ repository:
```
cp dias_kuksa.val/kuksa.val/clients/feeder/dbc2val/dbcfeeder.py kuksa.val/clients/feeder/dbc2val/
```

Copy the mapping file used by the __dbcfeeder.py__ and several additional files:
```
cp dias_kuksa/utils/in-vehicle/dbcfeeder_example_arguments/dias_mapping.yml kuksa.val/clients/feeder/dbc2val/
```
```
cp dias_kuksa.val/kuksa.val/clients/feeder/dbc2val/* kuksa.val/clients/feeder/dbc2val/
```

**The __dbcfeeder.py__ also requires a .dbc file which is not provided here due to confidential reasons.**

## Run dbcfeeder.py

Go to the location of the __dbcfeeder.py__
```
cd kuksa.val/clients/feeder/dbc2val/ 
```
Execute the script:
```
python3 dbcfeeder.py -d vcan0 -j ../../../certificates/jwt/super-admin.json.token --dbc can-db.dbc --mapping mapping.yml
```
