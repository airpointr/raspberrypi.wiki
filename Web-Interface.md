## Preview
The camera image and gesture preview is the main feature of the AirPointr Web Interface. The preview shows the exact camera viewfield that is processed for the gesture recognition. It is essentially intended to help setting up the camera and to showcase the different features. 

#### Set up your camera
With the help of the preview function you are able to monitor and adjust the camera angle. With the additional control elements zoom, mirror and flip you have the freedom to adapt the camera perspective for any possible use case.

As a measure to protect your privacy the preview with camera image is limited by a preview timeout. After a customizable period of time the live camera image is no longer accessible and a privacy notice is shown in the preview. The option how to set the preview timeout is discribed [here](https://github.com/airpointr/raspberrypi/wiki/Configuration). The default value for the preview timeout is set to 10 minutes and a warning is displayed in the web interface if the preview timeout is turned off

#### Explore the features
The recognized gestures are symbolically displayed as an overlay to the camera image. Therefore the preview can be used to explore the functionality of AirPointr and to get a feeling of how the different gestures work.



## Information and Licensing

## Logon function

<a name="websocket" /a>
## WebSocket compatibility

| Browser           | Version           | Operating System  | Success           |
|-------------------|-------------------|-------------------|:-----------------:|
| Internet Explorer | 11.0.9600.18161   |  Win 8  (64-bit)  | ✓                 |
| Firefox           | 44.0              |  Win 8  (64-bit)  | ✓                 |
| Google Chrome     | 48.0.2564.97 m    |  Win 8  (64-bit)  | ✓                 |
| Internet Explorer | 11.0.9600.18204   |  Win 7  (64-bit)  | ✓                 |
| Firefox           | 44.0              |  Win 7  (64-bit)  | Laggy             |
| Google Chrome     | 48.0.2526.111 m   |  Win 7  (64-bit)  | Laggy             |
| Firefox           | 44.0.2            |  Ubuntu 14.04 (64-bit)  | ✓                 |
| Chromium          | 48.0.2564.82      |  Ubuntu 14.04 (64-bit)  | ✓                 |
| Firefox           | 43.0              |  Android 5.5.1    | ✓                 |
| Chrome            | 47.0.2526.83      |  Android 5.5.1    | ✓                 |

Note that Browser and Operating System are not the only parameters regarding a smooth preview behaviour. Network aspects, as connection type (Wireless/Cable) or network traffic, can also have an impact on the performance.