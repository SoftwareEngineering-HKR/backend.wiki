# Bluetooth Device - Backend connection integration v1 
Start the backend with docker (note: if you use windows please read the repos README; where it talks about the Networkdiscovery, the same applies to bluetooth as well)

## Communication
The bluetooth devices should have following service and char ID:
```Python
SERVICE_UUID = bluetooth.UUID("12345678-1234-5678-1234-56789abcdef0")
CHAR_UUID    = bluetooth.UUID("12345678-1234-5678-1234-56789abcdef1")
```
### Communication sequence:
Server scans for bluetooth devices --> user can select device to connect to --> server tries to connect to bluetooth device --> server sends "rdy" to device --> device sends register message --> server responds with "reg" --> devices can either receive or send messages from now on
### Communication format
In general the pico sends its messages as JSON and the server responds just with a string.
As mentioned above the server will send "rdy" when it establishes a connection to a device. When the device receives this message it should respond with a JSON message in this format:
 ```JSON
{
	"type": "register",
	"deviceType": "light",
	"maxVal": 1,
	"minVal": 0,
	"sensor": False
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
A bluetooth device has to be paired through the websocket for the frontend. Connect to it using postman: `ws://localhost:8080`
After the server is started up you can scan for bluetooth devices if you send this message as JSON into the websocket:
  ```JSON
{
    "type": "get bluetooth devices",
    "payload": {}
}    
```
You will get a list of bluetooth devices in this format:
  ```JSON
{
	"type": "bluetooth devices",
	"payload": {
		"devices": [
			{"id":"4B:D8:DB:47:2A:DB","name":"Unknown"},
			{"id":"F8:B3:B7:62:5B:66","name":"Venus_F8B3B7625B66"},
			{"id":"52:3B:61:02:22:E2","name":"Unknown"},
			{"id":"2C:CF:67:98:64:DB","name":"picoTest1"}
		]
	}
}
```
Your device should show up in the list, so connect with it by sending this message:
  ```JSON
{
    "type": "connect bluetooth device",
    "payload": {
        "id": "2C:CF:67:98:64:DB"
    }
}
```
### Communicating with the device
If the device connected to your computer, it can be checked if the server has registered the device by looking into the db. I do this with a VScode extension called Database Client. The registered device should be in the device table. For now a user and a connection to the device has to be added via SQL: (change the device name)
```SQL
INSERT  INTO  "users"("password","username","type","id") VALUES('admin','admin','admin','6a77949f-4a2d-4d17-9fc2-62c7249d1a58');
INSERT  INTO  "user_devices"("id_user","id_device") VALUES('6a77949f-4a2d-4d17-9fc2-62c7249d1a58','YOURDEVICENAME');
```
Then the device's value (if its not a sensor) can be changed by connection via the websocket.
Then send:
  ```JavaScript
{
	"type":  "update value",
	"payload":
	{
		"id":  "YOURDEVICENAME",
		"value":  1
	}
}
```
The device should get an bluetooth message and change its state.

For devices like sensors the integration can be checked similarly. Add a connection to the device in the db as well. Then connect to the websocket. If everything worked and the device sends different values the websocket should show:
```JavaScript
{	
	"type":
		"update value",
		"payload":
			{
				"deviceID": "deviceTest1",
				"content":"26"
			}
}
```
That is all there is to test for now.
**Important**: Right now the only accepted device types are: 'light', 'button', 'gas', 'steam', 'humidity', 'buzz', 'servo', 'fan', 'display' so please send your register packet with the one of those types for testing.
