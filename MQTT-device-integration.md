# Device - Backend connection integration v1
What do you have to do:
 - start the backend with docker (note: if you use windows please read the repos README)
 - if the device discovery works correctly the devices should find the server automatically
 - They should send a connection request to the server via MQTT and then publish to the "register" topic.
 Register payload format:
 ```JSON
{
	"id": "DEVICEID",
	"type": "light",
	"maxVal": 1,
	"minVal": 0,
	"sensor": False
}
 ```
When that is done it can be checked if the server has registered the device by connecting to the websocket through postman.  
First create an account by sending a post request to: `http://localhost:8081/signup` with this body:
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
Now add a connection between your user and the device, the userId has to be retrieved from the database itself for now.
```JSON
{
    "type": "add user to device",
    "payload": {
        "userId": "YOURUSERID",
        "deviceId": "DEVICEID"
    }
}
```
then the device's value (if its not a sensor) can be changed:
 ```JSON
{
	"type":  "update value",
	"payload":
	{
		"id":  "DEVICEID",
		"value":  100
	}
}
```
The device should get an MQTT message and change its state.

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
