# HTML5 example

The HTML5 example is given in form of the gesture preview in the web interface. You can get the source code [here](http://airpointr.github.io/raspberrypi/wiki/web_interface_index.htm). The javascript code blocks marked with <!-- gesture preview on top of preview image --> shows how to:

## Establish a websocket connection 
How to open a websocket connecection is impelmented in the function **initSocket()**. To open the connection you first have to specify the URI (Uniform Resource Identifier), which in the end looks like something like this:  
```bash
ws://myraspi:8081/airpointr
```
With this URI the websocket connection can be established by creating a new socket instance:
```bash
mySocket = new WebSocket(URI);
```
For this socket a few event hanndler functions can be specified, as you can see in the code. For the reception of the AirPointr messages the event handler mySocket.onmessage is linked with our function for the extraction of the pointer information **onPointer(msg)**.


## Extract and use the pointer input information  
The function **onPointer(msg)** parses the datafield of the received AirPointr message. The command
```bash
var pointrData = JSON.parse(msg.data);
```
gives back the struct that the message contains. The exact structure of this struct is shown [here](https://github.com/airpointr/raspberrypi/wiki/API#message). Additionally you can obtain some possible use cases from the example code.

