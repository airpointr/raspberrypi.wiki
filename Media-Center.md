# Remote controlling Kodi with AirPointr

Kodi is an open source media center with a customisable graphical user interface that supports almost any kind of platform. With the AirPointr client you are able to control Kodi remotely with your Raspberry Pi. Running AirPointr and Kodi on the same Raspberry Pi is not recommended, as due to Kodi's extensive GUI the performance of the AirPointr service can be reduced in certain cases. The AirPointr client for Kodi, written in python, can be downloaded [here](https://github.com/airpointr/raspberrypi/tree/master/examples/Python/Kodi).

## Requirements

1. Kodi, installed on a platform of your choice ([Kodi Media Center](https://kodi.tv/download/))
2. Access to the Kodi GUI for the basic configuration
3. The AirPointr client needs a python interpreter, which is generally already present on your Raspberry Pi
4. The AirPointr client script makes use of the python package python-jsonrpc, which has to be installed first:  
  * We recommend using the python package managment tool pip, for the installation of the additional package  
→ Documentation and installation guide: https://pip.pypa.io  
  * To install python-jsonrpc with pip just use the command:  
`sudo pip install python-jsonrpc`

## Configurating Kodi

The client script makes use of the webserver service of the Kodi media center. So this service has to be enabled in order to use the client:
* Over the Kodi GUI:  Settings → Services → Webserver → Allow control of Kodi via HTTP

<p align="center">
  <a href="https://github.com/airpointr/raspberrypi/wiki/Music-Player"><img width="700" alt="Kodi Webserver" src="http://airpointr.github.io/raspberrypi/wiki/kodi_activating_webserver.png"/></a>
</p>

The Kodi AirPointr Client only controls the very basic functions of Kodi, therefore you have to select the media files that should be played with the Kodi GUI and start the player, before the playback control functions of the script can be used.  


## Get the client running

Before starting the AirPointr client for Kodi you have to specify the hostname or IP address (KODI_HOST) of the device that runs Kodi and the Kodi webserver port (KODI_PORT) in the python file (kodi_airpointr_client.py). Just follow the instructions given in the file. After changing the python file acccording to your setup, you can run the client on the Raspberry Pi that runs the AirPointr service with the command: 

    python <path_to_client_script>/kodi_airpointr_client.py

When the AirPointr sevice is running, the client registers to the service and gets the Pointer Information over the ethernet loopback interface. Note that Kodi has to be already running when starting the client and playback control is not working until you start playing a media file on Kodi.

## Gestures and Control Functions

The client provides the basic Kodi control functions volume control and plaback control (play, pause, next track and previous track).
For the volume control the [circle gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#1-circle) is used. To change the volume use your hand to draw circles in the viewfield of the camera. After the first circle the volume control is activated and further circle movement leads to a volume change. When the circle is activated you are free to change the direction of your movement, so you can adjust the volume in both directions. Clockwise movement leads to volume increase and counterclockwise movement to a decrease.


For the playback functions there are two gestures that can be used:  

#### 1. Control with the [wipe gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#2-wipes)  

The control works as shown in the following scheme:

***

Playback state: Pause
* wipe form left to rigth -> playback command: start playing
* wipe form right to left -> playback command: start playing previous track

***

Playback state: Play
* wipe form left to rigth -> playback command: start playing next track
* wipe form right to left -> playback command: pause playback 

To use the Wipe Gesture for the playback control, run the client named "kodi_airpointr_client.py".

#### 2. Control with the [Smart Circle Gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#4-smart-circle)

In this case the first turn after the activation circle is used for the playback control. The volume control is activated after two additional turns after the activation. In the beginning it may be necessary to check your hand movement in the gesture preview of the web interface to correctly trigger the desired action. After a while you should be able to control the actions without the visual feedback.
  
The four segments of the smart circle trigger the different playback commands:
* Segment Up/North: Toggle Play/Pause
* Segment Down/South: Stop
* Segment Left/West: Previous Track
* Segment Right/East: Next Track

To use the Smart Circle Gesture for the playback control, run the client named "kodi_airpointr_client_smartcircle.py".