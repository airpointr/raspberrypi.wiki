Currently the AirPointr service recognizes the following gestures:

## 1. Circle
The circle gesture is triggered by a circular hand movement.  
<p align="center">
  <img width="500" alt="Circle Gesture" src="http://airpointr.github.io/raspberrypi/wiki/circle_with_preview.gif"/>
</p>  
Once the hand movement has completed a full circle, the circle specific output variables become valid. A detailed explanation of these variables can be found [here](https://github.com/airpointr/raspberrypi/wiki/API#pointer-messages). Typical use cases for the circle gesture are for example any kind of menu selection or controlling the volume of a device.

## 2. Wipes
The wipe gesture is triggered by a continuous horizontal hand movement that covers a major part of the cameras viewfield. The ouput differentiates between a left wipe and a right wipe. This information is reflected in the pointer message as described [here](https://github.com/airpointr/raspberrypi/wiki/API#message).
<p align="center">
  <img width="500" alt="Wipe Gesture" src="http://airpointr.github.io/raspberrypi/wiki/wipe_with_preview.gif"/>
</p> 

The recognition of the wipe gesture is dependent on the selected camera zoomfactor. With zoomfactor 1 wipes can be triggered in a camera distance from 10cm to about 1 meter. With an increased zoomfactor, wipes can be performed in a greater distance. But due to the reduced viewfield of the camera, you have to take the camera orientation into account.

## 3. Pointer
The AirPointr service recognizes the position of a moving hand and exports the position coordinates with respect to the viewfield of the camera. These coordinates can be used for any kind of pointer based user interface.  

<p align="center">
  <img width="500" alt="Pointer" src="http://airpointr.github.io/raspberrypi/wiki/pointer_with_preview.gif"/>
</p>

Additionally to the pointer coordinates there are the two output variables "active" and "moving" that reflect the current pointer status. The definition of these variables can be found [here](https://github.com/airpointr/raspberrypi/wiki/API#pointer-messages).

## 4. Smart Circle

The smart circle is triggered by a circular hand movement like the normal circle.  

<p align="center">
  <img width="500" alt="Pointer" src="http://airpointr.github.io/raspberrypi/wiki/smart_circle_with_preview.gif"/>
</p>

The smart circle gesture adds the possibility to distinctly select one of four segments by the way the hand quits the circular movement. The segment is selected if you move your hand from the desired segment through the middle of the drawn circle. No selection is made if you quit your movement staying outside the circle.
