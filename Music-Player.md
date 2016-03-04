# MPD AirPointr Client

In the standard application the client script is running on the same machine as the AirPointr service and the music player that should be controlled.
Generally it is possible to run these three components on seperate machines, but it works 
just as well with all three running on the same Raspberry Pi. The python script can be found [here](https://github.com/airpointr/raspberrypi/tree/master/examples/Python/MPD).

## Requirements and Groundwork

1. The client needs a python interpreter, which is generally already present on your Raspberry Pi
2. The client script makes use of the python package [mpd2](https://pypi.python.org/pypi/python-mpd2), which has to be installed first:  
  * We recommend using the python package managment tool pip, for the installation of the additional package  
    → Documentation and installation guide: https://pip.pypa.io  
  * To install MPD with pip just use the command: `sudo pip install python-mpd2`

## Starting MPD

In the standard configuration, MPD listens to port 6600 on localhost for control input. The configuration of the script only has to be changed if the client script runs on a different machine.
As the Airpointr client only controls playback and volume, you have to setup your playlist with a different mpd-client i.e. mpc (music player client).

## Get the client running

If AirPointr service, MPD and client are running on the same Raspberry Pi, the client script can be used without alterations.
Just start the script with the command:  
`python <path_to_client_script>/mpd_airpointr_client.py`  

When the AirPointr sevice is running, the client registers to the service and gets the Pointer Information over the ethernet loopback interface.

## Gestures and Control Functions

The client provides the basic MPD control functions volume control, play, pause, next track and previous track.
For the volume control the [circle gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#1-circle) is used. To change the volume use your hand to draw circles in the viewfield of the camera. After the first circle the volume control is activated and further circle movement leads to a volume change. When the circle is activated you are free to change the direction of your movement, so you can change the volume in both directions. Clockwise movement leads to volume increase and counterclockwise movement to a decrease. (Note that the effective circle direction is affected by the options mirror and flip that can be configured over the [web interface](https://github.com/airpointr/raspberrypi/wiki/Web-Interface#set-up-your-camera))


For the playback functions there are two gestures that can be used:  

#### 1. Control with the [wipe gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#2-wipes)  

The control works as shown in the following scheme:
 

***

MPD state: Stop, Pause
* wipe form left to rigth -> playback command: start playing
* wipe form right to left -> playback command: start playing previous track
 

***
 
MPD state: Play
* wipe form left to rigth -> playback command: start playing next track
* wipe form right to left -> playback command: pause playback  

To use the Wipe Gesture for the playback control, run the client named "mpd_airpointr_client.py".

#### 2. Control with the [Smart Circle Gesture](https://github.com/airpointr/raspberrypi/wiki/Gestures#4-smart-circle)

In this case the first turn after the activation circle is used for the playback control. The volume control is activated after two additional turns after the activation. In the beginning it may be necessary to control your hand movement in the gesture preview of the web interface to correctly trigger the desired action. After a while you should be able to control the actions without the visual feedback.
  
The four segments of the smart circle trigger the different playback commands:
* Segment Up/North: Toggle Play/Pause
* Segment Down/South: Stop
* Segment Left/West: Previous Track
* Segment Right/East: Next Track

To use the Smart Circle Gesture for the playback control, run the client named "mpd_airpointr_client_smartcircle.py".


# Rune Audio

With Rune Audio you can turn your Raspberry Pi into a headless network audio player with a shiny and easy to use web interface. With AirPointr you can add gesture control for the basic control functions playback control and volume control.

To get Rune Audio running on your Raspberry Pi, visit [Rune Audio (Quick Start)](http://www.runeaudio.com/documentation/quick-start/quick-start-guide/) and follow the instructions for the installation and configuration.

Once you got a running Rune Audio System, you only have to install AirPointr on the Rune Audio system ([Installation Guide](https://github.com/airpointr/RaspberryPi/wiki/Installation)) and run the MPD AirPointr Client as described above.
Rune Audio uses MPD (Music Player Deamon) for playing audio files, so by giving control inputs to MPD we automatically have the control over Rune Audio playback and volume.