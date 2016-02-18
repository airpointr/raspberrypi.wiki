**Please do not mix up the AirPointr Raspberry Hardware ID with the Raspberry Pi serial number.**

The license generation process requires the AirPointr Raspberry Hardware ID (**this is not the Raspberry Pi serial number**) and your email address. During the payment processing you will be asked to enter your Hardware ID and your email address.

The Hardware ID is calculated by AirPointr Raspberry. If you have not yet downloaded your [free trial](https://github.com/airpointr/raspberrypi/wiki/Releases) version, it is time to do so now. Without a license AirPointr will run in a demo mode that will cease to output any gesture data after 30 minutes of **system up-time**. You can buy a license for AirPointr Raspberry at [[https://airpointr.com/raspberry-pi]].

After you have completed the [installation](https://github.com/airpointr/raspberrypi/wiki/Installation), there are two ways to retrieve the hardware id.

## Retrieving the hardware ID using the console

Verify your installation and retrieve the hardware ID by executing "airpointr" with the "--hardware-id" argument.

```bash
pi@raspberry ~ $ airpointr --hardware-id
Hardware ID: D80AF106160C4287BD882DE842087E9159E774675CFB

pi@raspberry ~ $ 
```

This will output the hardware ID for your Raspberry Pi, which you will need when purchasing a license.

## Using the web-interface

Once the AirPointr service is running, you are able to open the web interface with any recent browser.
The embedded webserver is running on port 8080 by default.
```bash
http://<IP or hostname of Your Raspberry Pi>:8080 
```

Selecting the menu option "License Info" will show a page similar to the image below

<p align="center">
  <img width="700" alt="Hardware ID on Web Interface" src="http://airpointr.github.io/raspberrypi/wiki/where_to_find_hardware_id.png"/>
</p>

Either way you can easily copy/paste the hardware ID into the form shown when purchasing your license.