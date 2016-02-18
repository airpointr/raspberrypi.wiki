# Kodi AirPointr Client

In the standard application the client script is running on the same machine as the AirPointr service and the kodi media-player that should be controlled.
Generally it is possible to to run these three components on seperate machines, but it works 
just as well with all three running on the same Raspberry Pi. The python script can be found [here](https://github.com/airpointr/raspberrypi/tree/master/examples/Python/Kodi).

## Requirements

1. Kodi has to be installed on your Raspberry Pi ([How to install Kodi](http://kodi.wiki/view/HOW-TO:Install_Kodi_on_Raspberry_Pi))
2. You need a display and a keyboard to configure Kodi
3. The client needs a python interpreter, which is generally already present on your Raspberry Pi
4. The client script makes use of the python package python-jsonrpc, which has to be installed first:  
  * We recommend using the python package managment tool pip, for the installation of the additional package  
-->Documentation and installation guide: https://pip.pypa.io  
  * To install python-jsonrpc with pip just use the command: `sudo pip install python-jsonrpc`

## Configurating Kodi

The client script makes use of the webserver service of the Kodi mediaplayer. So this service has to be enabled in order to use the client:
* Over the Kodi GUI:  Settings → Services → Webserver → Allow control of Kodi via HTTP

The Kodi AirPointr Client only controls the very basic functions of Kodi, therefore you have to select the media files that should be played with the Kodi GUI and start the player, before the playback control functions of the script can be used.  
As both applications AirPointr and Kodi use port 8080 as default for the web interface access, at least one has to be changed in order to run both applications parallel.


## Get the client running

If AirPointr service, Kodi and AirPointr client should run on the same machine, the client script can be used without alterations.
* Just start the script with the command: 
<pre>
python \<path_to_client_script>/kodi_airpointr_client.py
</pre>
When the AirPointr sevice is running, the client registers to the service and gets the Pointer Information over the ethernet loopback interface.

## Gestures and Control Functions

The client provides the basic Kodi control functions volume control and plaback control (play, pause, next track and previous track).
For the volume control the [circle gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#1-circle) is used. To change the volume use your hand to draw circles in the viewfield of the camera. After the first circle the volume control is activated and further circle movement leads to a volume change. When the circle is activated you are free to change the direction of your movement, so you can adjust the volume in both directions. Clockwise movement leads to volume increase and counterclockwise movement to a decrease.


The playback functions are controlled with the [wipe gesture](https://github.com/airpointr/RaspberryPi/wiki/Gestures#2-wipes) .
The control works as shown in the following scheme:

***

Playback state: Pause
* wipe form left to rigth -> playback command: start playing
* wipe form right to left -> playback command: start playing previous track

***

Playback state: Play
* wipe form left to rigth -> playback command: start playing next track
* wipe form right to left -> playback command: pause playback