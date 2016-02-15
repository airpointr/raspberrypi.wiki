**Please do not mix up the AirPointr Raspberry Hardware ID with the Raspberry Pi serial number.**

The Hardware ID is calculated using the AirPointr Raspberry application. If you have not yet downloaded your [free trial](https://github.com/airpointr/raspberrypi/wiki/Releases) version, it is time to do so now. [Get it here!](https://github.com/airpointr/raspberrypi/wiki/Releases). Without a license AirPointr will run in a demo mode that will cease to output any gesture data after 30 minutes of **system up-time**. You can buy a license for AirPointr Raspberry at [[https://airpointr.com/raspberry-pi]].

The license generation process requires the AirPointr Raspberry Hardware ID (**this is not the Raspberry Pi serial number**) and your email address. During the payment processing you will be asked to enter your Hardware ID and your email address.

After you have completed the [installation](https://github.com/airpointr/raspberrypi/wiki/Installation), there are two ways to get the hardware id.

## Retrieve the hardware ID from console

Verify your installation and retrieve the hardware ID by executing "airpointr" with the "--hardware-id" argument.

```bash
pi@raspberry ~ $ airpointr --hardware-id
Hardware ID: D80AF106160C4287BD882DE842087E9159E774675CFB

pi@raspberry ~ $ 
```

This will print your hardware ID for your Raspberry Pi, which you will need when purchasing a license.

## Using the web-interface

Once the AirPointr service is running, you are able to call the web interface with:

```bash
http:\\<IP or hostname of Your Raspberry Pi>:<http-port(default=8080)> 
```

Selecting the menu option "License Info" will get you the following view: 

<p align="center">
  <img width="700" alt="Hardware ID on Web Interface" src="http://airpointr.github.io/raspberrypi/wiki/where_to_find_hardware_id.png"/>
</p>