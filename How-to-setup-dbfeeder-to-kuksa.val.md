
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
mkdir -p kuksa.val/clients/feeder/dbc2val/ 
```
```

```
