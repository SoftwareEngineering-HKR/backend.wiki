# Authentication
## Signup
To create a user account a POST request can be sent to `http://localhost:8081/signup` with following body:
```JavaScript
{
    username: "example",
    password: "password"
}
```
This puts a refresh token into a cookie with the name jwt and it returns the access token that can be used to connect to the websocket.
## Login
To login an already existing user send a POST request to `http://localhost:8081/login`, the body is the same as for the signup:
```JavaScript
{
    username: "example",
    password: "password"
}
```
Here a cookie and an access token is returned too.
## Logout
To logout the user and invalidate their refresh token the `http://localhost:8081/logout` route can be used with POST. The access token must be provided in the authorization header as a bearer token.
## Refresh
To get a new access token & refresh token the refresh route can contacted `http://localhost:8081/refresh`. It reads the refresh token from the cookie, validates it and if everything went well, replaces it with a new one and returns a new access token.
# Websocket
These is the general format of the messages exchanged between the frontend and backend:
```JavaScript
{
	type: "example",
	payload: 
		{
			example_field: "the content of the payload differs"
		}
}
```
Connect to the websocket with the access token from the authentication: `ws://localhost:8080?token=<YOURTOKEN>`
## Available Messages frontend -> backend:
### Section: Room
#### Get Rooms
Message to retrieve list of rooms.
```JavaScript
{
    type: "get all rooms",
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
    type: "rooms",
    payload: {
        rooms: [
            {
                id: "b268acd6-b0a7-4efc-b07b-0201b7be7cb7",
                name: "test"
            }
        ]
    }
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Could not get all rooms."
		}
}
```
</details>

#### Create Room
Can add room to db.
```JavaScript
{
	type: "create room",
	payload: 
		{
			name: "ROOMNAME"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
    type: "action response",
    payload: 
        {
            statusCode: 200,
            message: "Successfully created room ROOMNAME"
         }
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to create room!"
		}
}
```
</details>

#### Update Room
Update the name of a room
```JavaScript
{
	type: "update room",
	payload: 
		{
			id: "roomID",
			name: "new Name"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
    type: "action response",
    payload: 
        {
            statusCode: 200,
            message: "Successfully updated room roomID"
         }
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to update room!"
		}
}
```
</details>

#### Delete Room
Delete a room
```JavaScript
{
	type: "delete room",
	payload: 
		{
			id: "roomID"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
    type: "action response",
    payload: 
        {
            statusCode: 200,
            message: "Successfully deleted room roomID"
         }
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to delete room!"
		}
}
```
</details>

### Section: Device
#### Get all devices
This message gets all devices that are available, every device is listed with its connected users.
```JavaScript
{
    type: "get all device info"
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
    "type": "device info",
    "payload": {
        "devices": [
            {
                "id": "someSensor",
                "room": null,
                "type": "steam",
                "online": true,
                "ip": "127.0.0.1",
                "name": null,
                "description": null,
                "sensor": true,
                "value": "82",
                "max_value": "100",
                "min_value": "0",
                "scale_name": null,
                "users": [
                    {
                        "id": "23c272fa-80b7-43e7-976b-f6c38e39de52",
                        "type": "user",
                        "username": "test3"
                    },
                    {
                        "id": "0790e354-8f4b-4fd4-b54b-a3756f19bf81",
                        "type": "admin",
                        "username": "example"
                    },
                    {
                        "id": "ddb4cd12-95dd-4a44-aa31-131dbb25df40",
                        "type": "admin",
                        "username": "user"
                    }
                ]
            }
        ]
    }
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Could not get device info."
		}
}
```
</details>

#### Get Bluetooth devices
This should be used for the "manual" connection process. This will retrieve a list of close bluetooth devices that are not connected to anything right now [format](#bluetooth-device-list), the admin should then choose a device which they want to connect to and connect to it with the next message.
```JavaScript
{
	type: "get bluetooth devices",
	payload: {}
}
```
<details>
<summary>Response</summary>

on success:  
```JavaScript
{
	type: "bluetooth devices",
	payload: 
	{
		devices: [
            {
                id: "2C:CF:67:98:64:DB",
                name: "picoTest1"
            },
            {
                id: "F8:B3:B7:62:5B:66",
                name: "Venus_F8B3B7625B66"
            },
            {
                id: "C6:70:45:D9:6F:05",
                name: "Triones:C67045D96F05"
            },
            {
                id: "77:60:A8:09:66:47",
                name: "Unknown"
            }
        ]
	}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Bluetooth scan failed."
		}
}
```
</details>

#### Connect to Bluetooth device
This will pair with the bluetooth device and enable communication to and from it.
```JavaScript
{
	type: "connect bluetooth device",
	payload: 
		{
			id: "testDevice"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Bluetooth device successfully connected to network!"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Bluetooth connection to device failed."
		}
}
```
</details>

#### Update Device
Update the name & description of device
```JavaScript
{
	type: "update device",
	payload: 
		{
			id: "exampleDevice",
			name: "new Name",
			description: "new description"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Successfully updated device deviceID"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to update device!"
		}
}
```
</details>

#### Update Device Room
Update the assigned room of a device
```JavaScript
{
	type: "update device room",
	payload: 
		{
			deviceId: "deviceId",
			roomId: "roomId"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Successfully updated deviceId's room"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to update device room!"
		}
}
```
</details>

#### Delete Device
Delete a device
```JavaScript
{
	type: "delete device",
	payload: 
		{
			id: "deviceID"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Successfully deleted device deviceID."
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to delete device!"
		}
}
```
</details>

#### Remove Your Device Association
Removes the specified device from the logged in user
```JavaScript
{
	type: "delete yourself from device",
	payload: 
		{
			deviceId: "deviceID"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Successfully deleted user from device!"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to remove user from device."
		}
}
```
</details>

#### Update device value
Change the state of a device. (Example: switch light from off to on)
```JavaScript
{
	type: "update value",
	payload: 
		{
			id: "deviceID",
			value: "1"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 403,
			message: "User has no access to requested device"
		}
}
```
if general backend error:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Device could not be contacted"
		}
}
```
</details>

if success: So here we dont get an immediate response as the device has to be contacted. The best way to show an successful value update would be to have a timer from where the update command has been send from the frontend to see if a `update value` message comes back within a certain time-frame. (More on the message later) If no message arrives then an error should be displayed to the user as we should assume that the device did not change its state.
### Section: Admin
#### Get users
Message to get a list of all users.
```JavaScript
{
    type: "get users"
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
    "type": "users",
    "payload": {
        "users": [
            {
                "id": "ddb4cd12-95dd-4a44-aa31-131dbb25df40",
                "username": "user",
                "type": "admin"
            }
        ]
    }
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to get users."
		}
}
```
</details>

#### Update user role
Message to update the role of a user, can be used for both promoting and demoting users. The role can either be "admin" or "user".
```JavaScript
{
	type: "update user role",
	payload: 
		{
			userName: "exampleName",
			role: "admin"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "User role updated successfully!"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Error, could not update the user to desired role!"
		}
}
```
</details>

#### Delete user
Message to delete a user from the DB
```JavaScript
{
	type: "delete user",
	payload: 
		{
			userName: "exampleName",
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Deleted user successfully!"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Error in deleting user!"
		}
}
```
</details>

#### Assign device to user
Message to connect a user to a device (so that the user has access to control the device)
```JavaScript
{
	type: "add user to device",
	payload: 
		{
			userId: "6a77949f-4a2d-4d17-9fc2-62c7249d1a58",
			deviceId: "testDevice"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Successfully assigned device to user!"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to connect user to device"
		}
}
```
</details>


#### Remove User Device Association
Removes the specified device from the specified user
```JavaScript
{
	type: "delete user from device",
	payload: 
		{
			deviceId: "deviceID",
                        userId: "userID"
		}
}
```
<details>
<summary>Response</summary>

on success:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 200,
			message: "Successfully deleted user from device!"
		}
}
```
on failure:
```JavaScript
{
	type: "action response",
	payload: 
		{
			statusCode: 500,
			message: "Failed to remove user from device."
		}
}
```
</details>


## Available Messages backend -> frontend:
### Device list
Initial list of devices that the user has access to when connection is established. (note that fields like schedule are still missing)
```JavaScript
{
    type: "inital devices",
    payload: {
        devices: [
            {
                id: "deviceTest1",
                room: null,
                type: "light",
                online: false,
                ip: "127.0.0.1",
                name: null,
                description: null,
                value: 0,
                max_value: 1,
                min_value: 0,
                sensor: false,
                scale_name: null
            }
        ]
    }
}
```
### Notification when device changes state
Update that a device emits when it changed its state
```JavaScript
{
	type: "update value",
	payload: 
		{
			deviceID: "deviceID",
			content: 25
		}
}
```

### Update device online state
Update that a device emits when it goes on- or offline. In the example the device went offline.
```JavaScript
{
	type: "update device onlineState",
	payload: {
            deviceID: "2C:CF:67:98:64:DB",
            content: false
        }
}
```
### User gets assigned a new device
If a user is online and gets assigned a new device by the admin this is the message they receive.
```JavaScript
{
	type: "added new device",
    payload: {
        deviceID: "2C:CF:67:98:64:DB",
        content: {
            id: "2C:CF:67:98:64:DB",
            room: null,
            type: "gas",
            online: false,
            ip: "bluetooth",
            name: null,
            description: null,
            value: null,
            sensor: true,
            max_value: "100",
            min_value: "0",
            scale_name: null
        }
    }
}
```

### User gets device unassigned
Message that gets send to a user if a link between them and a device is removed.
```JavaScript
{
    type: "removed device from user",
    payload: {
        deviceID: "deviceId",
        content: {
            id: "deviceId",
            room: null,
            type: "light",
            online: true,
            ip: "127.0.0.1",
            name: "test",
            description: "test",
            sensor: false,
            value: "1",
            max_value: "1",
            min_value: "0",
            scale_name: null
        }
    }
}
```

For devices please use one of the python files.
Dont forget the add a connection from the device to the user via the [assign message](#assign-device-to-user).

