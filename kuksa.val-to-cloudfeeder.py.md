
## Requirements
```
sudo apt-get install mosquitto mosquitto-clients
pip3 install pygments
pip3 install -Iv cmd2==1.4.0
```
! Do not update cmd2 to latest version, it will not work!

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
Edit kuksa.val/kuksa_feeders/dbc2val/websocketconnector.py and change the **push** method as follows:

```
def push(self,path,value):
        req={}
     -> req['requestId']=str(self.request)
        self.request+=1
        req['action']="set"
        req['path']=path
        req['value']=str(value)
        self.queue.put_nowait(json.dumps(req))
```
Edit kuksa.val/clients/vss-testclient/cloudfeeder.py and change the **checkPath** method as follows:	
```
def checkPath(client, path):
     -> val = client.do_getValue(path)
     -> val = json.loads(val)
     -> val = val['value']

	if val == "---":
		return 0.0
	else:
		return float(val)
```
Edit /home/pi/kuksa/dias_kuksa.val/kuksa.val/clients/vss-testclient/testclient.py and change the **do_getValue** method as follows:
```
   def do_getValue(self, args):
        """Get the value of a parameter"""
        if self.checkConnection():
            resp = self.commThread.getValue(args.Parameter)
            print(highlight(resp, lexers.JsonLexer(), formatters.TerminalFormatter()))
        self.pathCompletionItems = []
     -> return resp
```
## Starting the cloud feeder

The cloud feeder module, located at kuksa.val/clients/vss-testclient/cloudfeeder.py, takes the following arguments:

1. JSON token for write-access to the server, argument ```-j or --jwt ```
2. Host URL, argument ```--host```
3. Protocol Port Number, argument ```-p or --port```
4. Credential Authorization Username, argument ```-u or ---username```, “{username}@{tenant-id}”
5. Credential Authorization Password, argument ```-p or --password```

```The username and password are set during the cloud setup 9-4. (username = auth-id)```

```https://dias-kuksa-doc.readthedocs.io/en/latest/contents/cloud.html#deployment-option-1-manual```

6. Server Certificate File, argument ```-c or --cafile``` 
7. Data Type, argument ```-t or -type```, possible values: ```telemetry or event```

### Example usage:

```  python3 cloudfeeder.py -j ../../certificates/jwt/super-admin.json.token --host mqtt.bosch-iot-hub.com -p 8883 -u pc01@t0d652261fbed4293a6a03e86d80a3c12 -P test -c iothub.crt -t telemetry ```