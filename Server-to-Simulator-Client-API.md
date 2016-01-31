# Introduction

The Simulator Client will provide an API for the server to push commands to.  It will mirror the [Vechicle Commands API](http://docs.timdorr.apiary.io/#reference/vehicle-commands) provided for the Tesla.

Connection will be initiated from the client to the server with the Simulator "logging in" to the server.  The client will provide an email address, or similar login matching the login required by the API provided on the server.  The server will return a vehicle ID which will be used in further messages from the server.  This will enable the client to facilitate simulating multiple vehicles should we need it.

# Transport

Via Websockets - http://www.html5rocks.com/en/tutorials/websockets/basics/

# Protocol

Each command from Server to Client will be sent as a JSON object, containing the vehicle ID, the command name and any parameters encapsulated as a sub-object.

JSON object keys and the command value will be underscored to match those used in the REST API.

The protocol may be extended in the future to allow arrays of commands to be sent at once.

## Examples

### Honk the Horn
```
{
   "vehicle_id": "abc1234",
   "command": "honk_horn"
}
```
[REST Reference](http://docs.timdorr.apiary.io/#reference/vehicle-commands/honk-horn/honk-horn)

### Set Temperature
```
{
    "vehicle_id": "abc1234",
    "command": "set_temps",
    "params": {
        "driver_temp": 23.7,
        "passenger_temp": 18.0
    }
}
```
[REST Reference](http://docs.timdorr.apiary.io/#reference/vehicle-commands/set-temperature/set-temperature)



