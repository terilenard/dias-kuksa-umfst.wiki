Pycan sender and receiver are two independent python modules used for feeding and retrieving CAN frames on/from the CAN bus.

## Installation
Both modules use the python-can library for sending/receiving CAN frames. 
The documentation for the library can be found at: 
[Python-CAN documentation](https://python-can.readthedocs.io/en/master/installation.html)

### Dependencies
Depending on the Python version used, install the python-can library

`pip install python-can`
or
`pip3 install python-can`


## Pycan-sender

## Pycan-receiver
The pycan-rec module performs the following tasks: upon receiving CAN frames on the physical bus, firstly it will replay the frames onto a virtual CAN bus and secondly it will forward the ID as well as the Payload of each frame to the Firewall module.

The communication with the Firewall module is done using named pipes.
The default path for the pipe can manually be set in the configuration file (i.e., config.py; the default path is /tmp/canfw_pipe). Moreover, the module offers logging possibilities, that is, writing the received frames in different types of log files (e.g., LOG, ASC, BLF)

### Configuration
The configuration for the module is found in config.py and has the following structure:

`LISTENER_TYPE`: The listener type will define the behavior of the module.

Possible values:

* `0 - Messages won't be printed on screen or written to file`

* `1 - Messages will be written to a LOG file`

* `2 - Messages will be written to a ASC file`

* `3 - Messages will be also written to a BLF file`


`SENT_LOG_FILE`: The filename and path for logging all the received CAN frames.

Default value =  "/var/log/dias-firewall/dfw.log"

`PIPE_PATH`: The pipe name and path used for communicating with the Firewall module.

Default value = "/tmp/canfw_pipe"

`CAN_CHANNEL_REC` and `CAN_CHANNEL_SEND`: The bus names for listening/replaying the received CAN frames. Recall, the module listens for CAN frames on a real bus and replays the received frames onto a virtual CAN bus.

Default values = 'can0' and 'vcan0'

`LOGFILE` : The name and path of the log file used for the internal logging of the module. The default logging level is set to DEBUG.

Default value = "pycan.log"




