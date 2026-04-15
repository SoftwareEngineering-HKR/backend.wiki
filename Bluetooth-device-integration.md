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
A bluetooth device has to be paired through the websocket for the frontend.
Connect the the websocket through postman. Then create an account by sending a post request to: `http://localhost:8081/signup` with this body:
```JSON
{
    "username": "user",
    "password": "password"
}
```
Update the users role from `user` to `admin` in the db. (Connect via the VSCode database client extension):  
```SQL
UPDATE USERS SET type='admin' WHERE username='user';
```
After send a login request to `http://localhost:8081/login`, this retrieves a new access token:
```JSON
{
    "username": "user",
    "password": "password"
}
```
Then connect to the websocket with the access token you got from before: `ws://localhost:8080?token=<YOURTOKEN>`  
Now you can scan for bluetooth devices if you send this message as JSON into the websocket:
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
If the device connected to your computer, it can be checked if the server has registered the device by looking into the db. I do this with a VScode extension called Database Client. The registered device should be in the device table.
Now add a connection between your user and the device, the userId has to be retrieved from the database itself for now.
```JSON
{
    "type": "add user to device",
    "payload": {
        "userId": "YOURUSERID",
        "deviceId": "DEVICEID"
    }
}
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
