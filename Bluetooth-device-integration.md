# Bluetooth Device - Backend connection integration
Start the backend with docker (note: if you use windows please read the repos README; where it talks about the Networkdiscovery, the same applies to bluetooth as well)

## Communication
The bluetooth devices should have following service and char ID:
```Python
SERVICE_UUID = bluetooth.UUID("12345678-1234-5678-1234-56789abcdef0")
CHAR_UUID    = bluetooth.UUID("12345678-1234-5678-1234-56789abcdef1")
```  
Additionally they should "SE-HKR" in their name, so that the backend can autoconnect to them.
### Communication sequence:
Server scans for bluetooth devices --> server tries to connect to bluetooth device with "SE-HKR" in their name --> server sends "rdy" to device --> device sends register message --> server responds with "reg" --> devices can either receive or send messages from now on
### Communication format
In general the pico sends its messages as JSON and the server responds just with a string.
As mentioned above the server will send "rdy" when it establishes a connection to a device. When the device receives this message it should respond with a JSON message in this format:
 ```JSON
{
	"type": "register",
	"deviceType": "light",
	"maxVal": 1,
	"minVal": 0,
	"sensor": false
}
 ```
 Then the server will respond with "reg" if everything went well. 
 #### Publishing values
 To send data to the server (eg. sensors) the values should be send as content of a JSON package like this:
  ```JSON
{
	"type": "publish",
	"value": 13
}
 ```
 #### Receiving  values
 When the device is not a sensor, but a light for example it will receive values from the backend. Those come in following format: "set;VALUE" example: "set;0".   
 ### Heartbeat
 To be able for the server to reconnect to lost devices a heartbeat system should be implemented. This means that the bluetooth device should periodically send a package of following structure:
   ```JSON
{
	"type": "ping",
}
 ```
 the server will respond with "pong". This should be checked by the device and if it has not received a "pong" message from the server within a certain timespan it has to automatically disconnect and re-advertise itself. (For testing I send a ping every 15s and I disconnected if the device has not received a pong reply within 30 seconds. The server will check every 5min if all bluetooth devices are there, if it recognizes that a bluetooth device is disconnected it will try to reconnect.
 ## Testing
### Pairing a device
A bluetooth device should automatically get paired with the server if it has "SE-HKR" in its bluetooth name.
### Communicating with the device
If the device connected to your computer, it can be checked if the server has registered the device by looking into the db. I do this with a VScode extension called Database Client. The registered device should be in the device table.
Now add a connection between your user and the device, the userId has to be retrieved from the database itself for now.
After send a login request to `http://localhost:8081/login`, this retrieves a new access token:
```JSON
{
    "username": "admin",
    "password": "password"
}
```
Then connect to the websocket with the access token you got from before: `ws://localhost:8080?token=<YOURTOKEN>`  
```JSON
{
    "type": "add user to device",
    "payload": {
        "userId": "YOURUSERID",
        "deviceId": "DEVICEID"
    }
}
```
Then the device's value (if its not a sensor) can be changed:  
```JSON
{
	"type":  "update value",
	"payload":
	{
		"id":  "DEVICEID",
		"value":  1
	}
}
```
The device should get an bluetooth message and change its state.

For devices like sensors the integration can be checked similarly. Add a connection to the device in the db as well. Then connect to the websocket. If everything worked and the device sends different values the websocket should show:
```JSON
{	
    "type": "update value",
    "payload": {
        "deviceID": "DEVICEID",
	"content":"26"
    }
}
```

Accepted device types are:
light, button, gas, steam, humidity, buzz, servo, fan, display, photo, motion, temperature, tilt, brightness, door, window
