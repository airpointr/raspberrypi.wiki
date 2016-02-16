AirPointr Raspberry runs as a background service. A connection is established through UDP. All messages are formatted as <a href="http://www.json.org/" target="_blank">JSON</a>.

* <a href="#discovery">Service discovery</a>
* <a href="#register">Register to a service</a>
* <a href="#message">Message format</a>

***

<a name="discovery" />
## Service discovery

Each AirPointr instance annouces itself using a broadcast on port 8980. The broadcast message is sent every 5 seconds.

The data field of the broadcast message holds the following information structure:

* **type:**       \<string\> "discovery" 
* **service:**    \<string\> "airpointr" 
* **hostname:**   \<string\> name of host
* **tag:**        \<string\> user defined service name
* **version:**    \<string\> current application version
* **services:**   List of \<string\> that are formatted "\<string\>:\<optional_argument\>:\<uint16\>"
    + **udp:**       \<uint16\> udp-port of gesture server, default = 8980
    + **http:**      \<uint16\> port of configuration webserver, default = 8080
    + **ws:**        \<string:uint16\> name:port of websocket interface, default = airpointr:8081

**Example message**
```javascript
{
	"type": "discovery",
	"service": "airpointr",
	"hostname": "raspberrypi",
	"tag": "",
	"version": "1.7.0",
	"services": [
		"udp:8980",
		"http:8080",
		"ws:airpointr:8081"
                ]
	}
}
```

<a name="register" />
## Registration

### UDP

A client is registered to the AirPointr service by sending a UDP package directed to the server using the UDP port published by the discovery message. The data field of the package has to include the keyword "register". The server enlists IP and Port of the received registration message as client, as long as the maximum number of clients (=10) is not exceeded. In response to the registration message the server sends a message with the following content:

* **op:**     \<string\> "register" 
* **success:** \<string\> <bool> // depending on the success of the registration procedure 

**Register client at server**
You register to the server by sending an UDP packet staring with "register". This packet has no specific 
format and anything after "register" will be ignored as will be any packet not starting with the _register_ keyword.

**Server answers client**
```javascript
{
	"op": "register",
	"success": true
}
```

### Websocket

As WebSockets are based on a TCP/IP stream no explicit registration procedure is necessary. After opening the connection to the WebSocket server it will immediately respond with a welcome message formed like this:
```javascript
{
   type:    "info",
   message: "MYESTRO AirPointr v1.0.0"
}
```
After this the server will send JSON messages identical to those of the UDP server on each pointer update.

<a name="message" />
## Pointer messages

On every update of the pointer application the server sends a UDP message to every enlisted client. This message contains the pointer information formated as follows:

* **type:**   \<string\> "pointer"
* **x:**      \<string\> x-coordinate [0..1]
* **y:**      \<string\> y-coordinate [0..1]
* **active:** \<boolean\> true if an object is being tracked
* **moving:** \<boolean\> true if the object is moving
* **events:** list of \<string\>s. Possible entries: "lwipe", "rwipe"
* **circle:**
  * **active:** \<boolean\> true if the activation circle was detected
  * **angle:** \<float\> accumulated change of angle
  * **phi:**   \<float\> Angle on the circle in a range of [0..2Pi]
  * **direction:** \<int\> 1: clockwise, -1: counter-clockwise
  * **rotation:**  \<int\> ???
  * **turns:**     \<int\> number of turn accumulated, >0 clockwise, <0 counter-clockwise
  * **segment:**   \<int\> [0..7]
* **license:** \<string\> "licensed", "demo" or "invalid"

**Example message**
```javascript
{
	"type": "pointer",
	"x": 0.5,
	"y": 0.25,
	"active": true,
	"moving": false,
	"events": [],
	"circle": {
		"active": true,
		"phi": 0,
		"direction": 1,
		"rotation": 1,
		"turns": 0,
		"segment": 0
	},
	"license": "licensed"
}
```