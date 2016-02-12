# Network Communication

AirPointr runs as a background service. A connection is established through UDP. All messages are formatted as [JSON](http://www.json.org/).

## Discovery

Each AirPointr instance annouces itself using a broadcast on port 8980. The broadcast message is sent every 5 seconds.

The data field of the broadcast message holds the following information structure:

* **type:**       \<string\> "discovery" 
* **service:**    \<string\> "aircircle" 
* **hostname:**   \<string\> name of host
* **tag:**        \<string\> user defined service name
* **version:**    \<string\> current application version
* **services:**
    + **udp:**       \<uint16\> udp-port of gesture server, default = 8980
    + **http:**      \<uint16\> port of configuration webserver, default = 8080
    + **ws:**        \<string:uint16\> name:port of websocket interface, default = airpointr:8081

## Registration

### UDP

A client is registered to the AirPointr service by sending a udp package directed to the server using the udp port published by the discovery message. The data field of the package has to include the keyword "register". The server enlists IP and Port of the received registration message as client, as long as the maximum number of clients (=10) is not exceeded. In response to the registration message the server sends a message with the following content:

* **op:**     \<string\> "register" 
* **success:** \<string\> true/false     // depending on the success of the registration procedure 

### Websocket
//todo

## Pointer messages

On every update of the pointer application the server sends a UDP message to every enlisted client. This message contains the pointer information formated as follows:

* **type:**   \<string\> "pointer" 
* **x:**      \<string\> x-coordinate [0..1]
* **y:**      \<string\> y-coordinate [0..1]
* **active:** \<boolean\> 
* **moving:** \<boolean\> 
* **events:** \<string\> "lwipe", "rwipe" or ""(empty)
* **circle:**
  * **active:** \<boolean\>
  * **angle:** \<float\> accumulated change of angle
  * **phi:**   \<float\> [0..2Pi]
  * **direction:** \<int\> 
  * **rotation:**  \<int\> 
  * **turns:**     \<int\> 
  * **segment:**   \<int\> [0..7]
* **license:** \<string\> "licensed", "demo" or "invalid"